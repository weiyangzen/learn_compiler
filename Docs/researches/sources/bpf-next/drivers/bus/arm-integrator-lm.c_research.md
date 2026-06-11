# Research: sources/bpf-next/drivers/bus/arm-integrator-lm.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/arm-integrator-lm.c`
- Purpose: detects populated ARM Integrator/AP logic-module slots and populates child platform devices from DT.
- Important symbols/config: fixed expansion base/stride constants; `integrator_ap_lm_probe()` reads slot presence from the AP syscon decode register; `integrator_lm_populate()` walks DT children and populates the child whose resource base matches a detected slot.
- Dependencies/integration: depends on syscon/regmap, DT address resources, and `of_platform_default_populate`; match table binds `"arm,integrator-ap-lm"`.
- Risks/study notes: only four slots are scanned and slot detection is hardware-register driven; DT child resources must exactly align with computed base addresses to be populated.
