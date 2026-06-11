# Research: sources/bpf-next/include/linux/root_dev.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/root_dev.h`
Purpose: exposes kernel root-device constants and the global `ROOT_DEV`. Important symbols: enum values `Root_NFS`, `Root_CIFS`, `Root_Generic`, `Root_RAM0`, each built from `MKDEV(...)`, plus `extern dev_t ROOT_DEV`.
Dependencies/integration: used by early boot / rootfs selection code. Risks/study notes: this is ABI-lite boot plumbing; values are encoded device numbers, not strings.
