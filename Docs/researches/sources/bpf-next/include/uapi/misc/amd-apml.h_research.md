# Research: sources/bpf-next/include/uapi/misc/amd-apml.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/misc/amd-apml.h`
Purpose: ioctl ABI for AMD APML/SBRMI mailbox, CPUID, MCA/MSR, and register-transfer operations. Important symbols are message structs (`apml_mbox_msg`, `apml_cpuid_msg`, `apml_mcamsr_msg`, `apml_reg_xfer_msg`), ioctl base `SB_BASE_IOCTL_NR`, and four `SBRMI_IOCTL_*` commands. Depends on `linux/types.h`; integration role is userspace access to platform management sideband protocols. Risks: several fields are overloaded input/output unions encoded into integers, so bit-level interpretation is essential.
