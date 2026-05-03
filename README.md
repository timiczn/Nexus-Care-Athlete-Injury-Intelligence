# Nexus-Care-Athlete-Injury-Intelligence
A structured analytics solution on top of four years of Nexus Care injury data, covering 15,000 recorded injury events across five sports
## Project Overview

Nexus Care is the medical and performance unit responsible for managing athlete health across multiple sports clubs, events, and regions. Despite logging thousands of injury cases annually, the organisation had no centralised way to monitor trends, evaluate treatment outcomes, or identify where injury risk was concentrated. Medical decisions were being made reactively, after athletes were already down, rather than from a position of data-driven foresight.
This project builds a structured analytics solution on top of four years of Nexus Care injury data, covering 15,000 recorded injury events across five sports.

<img width="1413" height="752" alt="Overview" src="https://github.com/user-attachments/assets/d55baf50-c0f8-43de-ab5d-05b4bbc8617e" />


[Click to Interact with the live dashboard here](https://app.fabric.microsoft.com/groups/600dc086-55e8-4e45-b0ec-3074f79c0b77/reports/beb7b067-8850-4409-9556-5c268648abbf/ed053548b90ba97966e0?experience=power-bi)

The goal was to move the organisation from reactive care to proactive intelligence by answering six core business questions:

1. Are injury rates increasing or decreasing year over year, and which months are most dangerous?
2. Which injury types cost the most to treat, and are they the same ones with the longest recovery times?
3. Are athletes returning to play on time, or are estimated recovery timelines consistently being missed?
4. Which age groups and genders carry the highest financial burden, and should prevention resources be reallocated?
5. Is the reinjury rate high enough to suggest that current rehabilitation protocols are failing?
6. Which sport events and competition levels are producing the most severe and costly injuries?

The analysis covers injury volume trends, treatment cost distribution, recovery time patterns, outcome effectiveness, recurrence rates, and risk concentration by sport, event, competition level, age, and gender.

---

## Data Structure

The dataset is organised as a star schema with one central fact table and seven supporting dimension tables. All relationships are built on surrogate keys.

**FactInjuries** — the core table with 15,000 rows and 15 columns. Each row represents a single injury event and contains the foreign keys linking to all dimension tables, along with the following measures: injury date, return date, season, days to recovery, minutes played in the last 30 days, cost of treatment in euros, and estimated days absent.

**DimPlayer** — contains demographic information for each athlete including player name, gender, and age. Linked to the fact table via `PlayerDimKey`.

**DimInjuryType** — classifies each injury across six attributes: injury type (e.g. Fracture, Muscle Strain), body part affected, severity level (Minor, Moderate, or Severe), injury cause (Contact, Overuse, Non-contact, or Fall), and a recurrence flag indicating whether the injury is a repeat occurrence. Linked via `InjuryTypeDimKey`.

**DimClub** — holds club and team information including club name, sport, competition level (Amateur or Professional), and playing surface type. Linked via `ClubDimKey`.

**DimEvent** — categorises the context in which the injury occurred: event type (Competition, Training, or Warm-up) and the specific event name (e.g. Champions League, Regional Tournament, Amateur Cup). Linked via `EventDimKey`.

**DimTreatment** — maps each treatment method (Massage, Surgery, Physiotherapy, Rest, Ice/Heat Therapy, Medication) to its recorded outcome (Fully Recovered, Recovered with Limitation, or Retired). Linked via `TreatmentDimKey`.

**DimLocation** — stores geographic location data for each injury. Linked via `LocationDimKey`.

**DimCoach** — contains coach and trainer identifiers associated with each injury event. Linked via `CoachDimKey`.

The schema supports flexible slicing across time, sport, severity, treatment method, age group, and competition level without requiring complex joins at the reporting layer.

---

## Key Insights and Findings

**Injury Volume and Cost**

The dataset records 15,000 injury events between 2022 and 2025, at a total treatment cost of €27.70 million. Injury volume held completely flat across the two full years on record, with both 2022 and 2023 recording exactly 5,000 cases and costs of €9.12 million and €9.18 million respectively. The organisation has not made measurable progress in reducing incident rates year over year despite having the underlying data available.

The 15,000 injuries translate to 730,641 total days lost, representing a significant and sustained availability deficit across all five sports.

**Severity and Cost Concentration**

Severe injuries represent only 15% of total cases (2,246 events) but account for €19.16 million, or 69% of all treatment expenditure. The average recovery time for a severe injury is 212 days, compared to the programme-wide average of 48.7 days. This concentration means a relatively small subset of the injury population is driving the majority of the financial and availability burden. Even a modest reduction in severe injury incidence would generate disproportionate financial savings.

**Injury Type Breakdown**

Fractures are the most frequently occurring injury at 2,043 cases, followed by Muscle Strains (1,486), Tendon Injuries (1,049), Concussions (1,001), and Back Strains (999). The most expensive injuries per case, however, are not necessarily the most common. Facial Injuries average €2,261 per case, Wrist Strains €2,138, and Rib Injuries €2,075. Achilles Injuries carry both a high per-case cost (€1,936) and the longest average recovery of any injury type at 53.6 days. Calf injuries follow at 52.7 days average recovery.

Knee, Shoulder, and Ankle are the three most affected body parts by volume, accounting for 4,537 injuries combined.

**Injury Cause and Event Context**

Injury causes are almost perfectly evenly distributed: Falls (25.8%), Overuse (25.0%), Non-contact (24.7%), and Contact (24.5%). No single mechanism dominates, which indicates that a prevention strategy targeting one cause in isolation would have limited impact. Interventions need to be broad-based.

Injuries are also distributed almost equally across Competition (5,101 cases), Training (4,978), and Warm-up (4,921) contexts. The near-equal contribution from warm-up sessions is particularly notable. Warm-ups are intended to reduce injury exposure, not represent a comparable risk window to competitive play. This pattern suggests warm-up protocols across clubs may need auditing for quality, duration, and supervision standards.

**Seasonal Risk Windows**

Two recurring danger windows appear consistently in the data. May and June are the peak months at 1,430 and 1,409 injuries respectively, driven by end-of-season fixture congestion and accumulated athlete fatigue. January is the third highest month at 1,402 cases, consistent with return-to-training loading spikes after the off-season. Together, January through June accounts for 8,245 injuries, or 55% of all annual incidents. The second half of the year averages around 1,126 cases per month. These windows are predictable and have repeated across multiple years, making them operationally manageable with the right resourcing plan.

**Recovery Timeline Data Quality**

A critical data quality issue was identified during analysis. Across all 15,000 records, the actual days to recovery and the estimated days absent are identical in every single case, producing zero variance across the entire dataset. This is not a plausible clinical outcome at this scale. The most likely explanation is that the estimated days absent field was populated retrospectively using the known recovery figure, rather than being recorded as a forward-looking clinical estimate at the point of injury. As a result, the organisation currently holds no meaningful data on whether its recovery predictions are accurate, and cannot measure whether rehabilitation is performing to timeline. This is a data governance issue requiring immediate correction at the point of data entry.

**Reinjury Rate**

19.8% of all recorded injuries (2,975 cases) are recurrences, meaning the athlete had sustained a prior injury of the same type. These cases carry a combined treatment cost of €5.38 million. Recurrent injuries show a slightly longer average recovery time (49.9 days vs 48.4 days for first occurrences) and a marginally higher retirement rate (5.7% vs 5.1%). Importantly, the severity profile of recurrent injuries closely mirrors that of first-occurrence injuries, with nearly 15% classified as severe. Athletes are not simply re-injuring at minor levels. In a programme managing 5,000 injuries per year, a 20% recurrence rate represents approximately 1,000 athletes annually cycling back through the injury system. This is a direct signal that return-to-play decision-making is not functioning as it should.

**Outcomes and Treatment**

79.9% of athletes achieved full recovery, 14.9% recovered with limitation, and 5.2% (782 athletes) retired. Of the 782 retirements, 109 came from within the severe injury cohort. All six treatment methods in use (Massage, Surgery, Physiotherapy, Rest, Ice/Heat Therapy, and Medication) produce broadly comparable outcome distributions, with full recovery rates ranging between 79% and 82% regardless of method. This consistency suggests outcomes are being driven more by injury severity at the time of presentation than by the treatment chosen, which reinforces the case for earlier detection and intervention over optimising the treatment response.

**Age and Gender**

Under 20 athletes carry the highest average cost per injury at €1,949, followed by the 36 to 40 group at €1,919. The 26 to 30 age group is the most cost-efficient cohort at €1,702 per case and the shortest average recovery at 46.2 days. In total, the Under 20 group accounts for €5.92 million in treatment costs, the highest absolute spend of any age band. Female athletes represent 65.5% of the injury caseload, which likely reflects squad composition rather than a meaningful risk differential. Male athletes show a slightly higher average cost per case (€1,899 vs €1,819) and slightly longer recovery times (49.9 vs 48.1 days).

**Sport and Competition Level**

Amateur athletes account for 70.7% of all injuries and consistently show higher average treatment costs (€1,887 vs €1,749) and longer recovery times (49.4 vs 47.0 days) than professional athletes. This is the inverse of what better access to professional medical care would predict and suggests the amateur population is underserved in terms of preventive care and rehabilitation resources. Boxing carries the highest total treatment cost at €5.91 million, followed by Tennis at €5.90 million. Both exceed the other three sports despite comparable injury volumes, pointing to higher severity profiles in those disciplines. By event, Amateur Cup (220 severe cases, €9,770 average severe cost) and Regional Tournament (201 severe cases, €10,015 average severe cost) are the most dangerous and costly injury contexts in the dataset.

---

## Recommendations

**Prioritise severe injury prevention above all else.** The financial case is unambiguous. Severe injuries consume 69% of the budget while representing 15% of cases. A 10% reduction in severe incidence translates to approximately €1.9 million in annual savings. Investment in biomechanical screening, structured pre-season risk stratification, and athlete load monitoring across all clubs should be treated as a financial intervention, not just a welfare one.

**Fix the estimated recovery field at the source.** The retrospective recording of estimated days absent renders it analytically useless. This field must be captured as a forward-looking clinical estimate at the point of injury, before the outcome is known. Until this is corrected, the organisation cannot measure whether its rehabilitation timelines are accurate or hold clinical teams accountable to them. This is a data entry process change, not a technical one.

**Conduct a formal review of return-to-play protocols.** A 19.8% reinjury rate is not acceptable in a well-functioning rehabilitation system. Objective functional clearance criteria, independent of time elapsed since injury, should replace or supplement whatever threshold is currently in use. The data does not specify how clearance decisions are being made, but the outcome data strongly suggests the bar is set too low.

**Audit warm-up protocols across all clubs.** The near-equal distribution of injuries across warm-up, training, and competition contexts is anomalous. Warm-ups should be reducing injury exposure, not contributing to it at the same rate as competitive play. A structured audit of warm-up duration, content, and supervision quality across clubs is warranted.

**Strengthen medical support for amateur athletes.** The data consistently shows amateur athletes are more expensive to treat and slower to recover than professionals despite making up the majority of the injury population. The severity concentration in amateur events further supports this gap. Targeted improvements in injury screening, physiotherapy access, and on-site medical coverage at amateur events would directly address the cost and recovery differential.

**Pre-plan resourcing around the January and May/June windows.** These periods account for more than half of all annual injuries and recur with enough consistency to be treated as predictable events rather than seasonal anomalies. Increased medical staffing, proactive squad workload reviews, and heightened monitoring protocols during these months represent low-cost interventions relative to the injury volumes they could prevent.

**Reallocate prevention resources toward the Under 20 and 36 to 40 age groups.** These two cohorts carry the highest cost per injury and represent the ends of the athletic career spectrum where physical conditioning and recovery capacity are most at risk. Dedicated programming for each group, including movement screening for younger athletes and load management for older ones, would directly target the highest-cost segments of the population.

---
