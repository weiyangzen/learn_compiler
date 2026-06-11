# Research: sources/bpf-next/include/uapi/linux/tps6594_pfsm.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/tps6594_pfsm.h`
Userspace ioctl ABI for the TPS6594 PMIC pre-configurable finite-state machine. `struct pmic_state_opt` carries retention/startup flags; ioctl commands such as `PMIC_GOTO_STANDBY`, `PMIC_SET_MCU_ONLY_STATE`, and `PMIC_SET_RETENTION_STATE` define the control surface. It depends on `<linux/const.h>`, `<linux/ioctl.h>`, and `<linux/types.h>`. Risk centers on semantic coupling to PMIC power-state behavior rather than complex layout; this is a small but hardware-critical control ABI.
