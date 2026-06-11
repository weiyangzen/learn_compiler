# Research: sources/bpf-next/include/uapi/linux/phantom.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/phantom.h`
Purpose: ioctl ABI for Phantom haptic-device register access. It defines single-register and multi-register structs (`phm_reg`, `phm_regs`), old and newer ioctl variants (`PHN_GET_REG`/`PHN_GETREG`, etc.), a feature-notification ioctl `PHN_NOT_OH`, and a few control-byte constants. Risks/study: direct register programming can have device side effects, and the duplicate pointer vs value ioctl forms suggest ABI evolution/compat baggage that user code must choose correctly.
