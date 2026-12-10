# Plan: Fluoroscope: phone AR view

| | |
|---|---|
| Part of | Ultima Ratio |
| Model | Opus |
| When | Day 5 |
| Depends on | Spitwire logs; Lodestar. |
| Feeds | Pit and drive-team debriefs. |

## Summary
A phone AR view of robot data (pose, paths, detections) overlaid on the robot or field.

## Scope
- Standard phone AR library
- Data link: from Spitwire logs after the match, never wireless on the robot or driver station during a match
- Overlays: pose, paths, detections, faults

**Not in scope:** Live in-match use (R707/R905)

## Phases
### Data
- [ ] Read Spitwire logs

### AR
- [ ] Overlays

## Done when
A Redwall match log plays back as an AR overlay on a phone.

## Open questions for Kickoff
- Android, iOS or both?


## Review (by reviewer agents)
Three fresh reviewer agents, none of them the author: **correctness**, **spec** (matches Lodestar, tests are real), **rules and privacy**. Findings must name a concrete failure. The author fixes, reviewers recheck, at most two rounds; anything still disputed goes to Thalia as a decision. 
Thalia gives the final yes or no to merge; nothing is pushed to `main` without it.

## Rules
See [RULES.md](../RULES.md) (recheck against the 2027 manual at Kickoff). R707/R905: no wireless on the robot or driver station; this only works off-field.
No student names, emails or driving data in code, commits, logs or test fixtures.

## Agent brief
Work on a branch in this repo. Read Lodestar first (from day 2). Build must pass, Rosetta's tests must pass (from day 2), Crucible must be green (from day 4). Report what is done, what is not, and what the reviewers found.
