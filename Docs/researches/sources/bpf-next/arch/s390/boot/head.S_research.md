# Research: sources/bpf-next/arch/s390/boot/head.S

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/head.S`
- Purpose: primary s390 boot assembly: IPL loader path, normal startup, lowcore/PSW initialization, facility verification, and program-check handler setup.
- Important symbols: `ipl_start` handles classic IPL paths and VM reader loading; `startup_normal` switches to 64-bit mode, initializes lowcore/control regs/timers/stack, sets new PSWs, and calls `sclp_early_setup_buffer`, `verify_facilities`, and `startup_kernel`; `startup_pgm_check_handler` captures register state into `pt_regs` and invokes `do_pgm_check`.
- Dependencies: lowcore layout constants, SCLP, facility checks, `head_kdump.S`, and many boot C helpers.
- Integration/risk/study notes: this is the architectural entry ABI and contains multiple legacy boot paths; lowcore/PSW setup is extremely sensitive to offsets and exact instruction sequencing.
