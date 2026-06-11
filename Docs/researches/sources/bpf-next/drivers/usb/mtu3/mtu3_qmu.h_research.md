# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_qmu.h

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_qmu.h`
- Purpose: Public QMU constants and function prototypes for the MTU3 driver.
- Important symbols:
  - Ring sizing: `MAX_GPD_NUM`, `QMU_GPD_SIZE`, `QMU_GPD_RING_SIZE`.
  - Buffer limits: `GPD_BUF_SIZE`, `GPD_BUF_SIZE_EL`.
  - API surface: queue control, GPD insertion/preparation, ring alloc/free, ISR/init/exit.
- Dependencies/integration:
  - Header assumes `struct qmu_gpd`, `struct mtu3_ep`, `struct mtu3_request`, and `struct mtu3` are defined elsewhere.
  - Used by MTU3 core/device endpoint logic to drive QMU.
- Risks:
  - Buffer-size constants are policy-critical for callers; mismatch with hardware generation would break descriptor programming.
- Study notes:
  - Minimal header; most semantics live in `mtu3_qmu.c`.
