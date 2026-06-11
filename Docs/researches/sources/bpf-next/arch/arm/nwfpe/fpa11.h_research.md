# Research: sources/bpf-next/arch/arm/nwfpe/fpa11.h

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/fpa11.h`
Purpose: central NWFPE type/state definition header. Important symbols: `GET_FPA11`, `GET_USERREG`, `struct roundingData`, `FPREG` union, `FPA11` layout, type tags (`typeSingle`, `typeDouble`, `typeExtended`), and public emulator function prototypes. Dependencies/integration: tied to `current_thread_info()->fpstate` storage and must match userspace-visible `struct user_fp`. Risks/study notes: layout stability matters; comments explicitly warn that `FPA11` and `FPREG` sizes/ordering are part of the external ABI.
