# Research: sources/bpf-next/arch/x86/boot/pmjump.S

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/pmjump.S`
Contains the actual mode-switch assembly: set PE in `CR0`, far jump into 32-bit code, reload flat segments, load TR/LDTR, clear general-purpose registers mandated by the boot protocol, and jump to the 32-bit kernel entrypoint with `%esi` holding `boot_params`. It is tiny but ABI-critical, and risks are entirely in register/segment/state correctness.
