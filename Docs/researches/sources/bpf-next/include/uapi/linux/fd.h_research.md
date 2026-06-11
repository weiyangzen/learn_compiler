# Research: sources/bpf-next/include/uapi/linux/fd.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fd.h`
- Purpose: full floppy-device ioctl ABI: geometry, formatting, drive parameters/state, FDC state, async write-error tracking, and raw-command submission.
- Important symbols: many structs (`floppy_struct`, `floppy_drive_params`, `floppy_drive_struct`, `floppy_fdc_state`, `floppy_raw_cmd`, etc.) and ioctls like `FDSETPRM`, `FDGETDRVPRM`, `FDRESET`, `FDRAWCMD`, `FDEJECT`.
- Dependencies/integration/risk: depends on `<linux/ioctl.h>` and `<linux/compiler.h>`; this is deeply legacy hardware ABI with pointer fields (`__user *`, kernel-private members visible in UAPI) and bit-packed semantics. Study note: raw command batching and many magic flags make this a sharp interface for tooling.
