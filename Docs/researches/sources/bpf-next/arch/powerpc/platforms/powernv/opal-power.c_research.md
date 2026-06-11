# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-power.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-power.c`
- Purpose: handles firmware-originated shutdown, reboot, EPOW, and DPO power-control messages.
- Important symbols/config: `detect_epow()`, `poweroff_pending()`, `opal_power_control_event()`, notifier blocks for `OPAL_MSG_SHUTDOWN`, `OPAL_MSG_EPOW`, `OPAL_MSG_DPO`, shutdown types `SOFT_OFF`/`SOFT_REBOOT`.
- Dependencies: OPAL EPOW/DPO query APIs, OPAL message notifiers, DT compatibility `"ibm,opal-v3-epow"`, orderly reboot/poweroff helpers.
- Integration role: registers notifiers during OPAL init, checks for already-pending power events, and translates firmware requests into orderly Linux actions.
- Risks: nonzero/unknown shutdown subtype is logged and ignored; EPOW filtering logic is class-specific and easy to misread.
- Study notes: EPOW/DPO support is detected from `/ibm,opal/epow`; SHUTDOWN notifier is always registered.
