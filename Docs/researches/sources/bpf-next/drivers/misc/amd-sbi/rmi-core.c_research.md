# Research: sources/bpf-next/drivers/misc/amd-sbi/rmi-core.c

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/amd-sbi/rmi-core.c`
Purpose: protocol engine and miscdevice ioctl layer for AMD SB-RMI/APML mailbox, CPUID, MCAMSR, and raw register transfer operations.
Important symbols: `rmi_mailbox_xfer()` implements mailbox sequencing with alert polling; `rmi_cpuid_read()` and `rmi_mca_msr_read()` perform revision-aware bulk transfers; `sbrmi_ioctl()` dispatches UAPI commands to copy_from_user/copy_to_user wrappers.
Dependencies: regmap, miscdevice, mutexes, polling helpers, and UAPI structs/constants from `amd-apml.h` via the header.
Integration role: shared functional core used by the I2C/I3C probe layer and optionally by hwmon for power-limit mailbox requests.
Risks: revision-specific protocol support is hardcoded to `0x10/0x20/0x21/0x31`; CPUID/MSR read paths only clear `cpu_in_out` on failure, while MCAMSR failure leaves output field untouched; ioctl exposure is privileged only by file mode, not finer-grained checks.
Study notes: rev `>= 0x21` uses extended thread fields and two-byte register addressing; mailbox completion uses `SBRMI_STATUS` software alert, while CPUID/MSR completion uses hardware alert.
