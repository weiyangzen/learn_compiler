# Research: sources/bpf-next/arch/m68k/fpsp040/fpsp.h

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/fpsp.h`
- Purpose: authoritative ABI/layout header for the FPSP stack frame, saved FPU state, local scratch area, tags, FPSR/FPCR bits, frame sizes, and vector constants.
- Important symbols: local offsets (`USER_FPCR`, `USER_FPSR`, `ETEMP`, `FPTEMP`, `WBTEMP`, `CMDREG1B`, `STAG`, `DTAG`), bit names (`sign_bit`, `snan_bit`, `inex2_bit`, `q_sn_bit`), masks (`dzinf_mask`, `ovfinx_mask`, `snaniop_mask`), and frame constants (`BUSY_SIZE`, `UNIMP_40_SIZE`, `IDLE_SIZE`).
- Dependencies: every assembly file here includes this header; all negative/positive offset addressing assumes the exact `link a6,#-LOCAL_SIZE` prologue documented in comments.
- Integration role: this is the contract that lets separate exception, rounding, and transcendental modules share the same saved frame and exception-state representation.
- Risks: any offset or bit-definition mismatch would silently corrupt trap handling; many routines assume aliasing like `LOCAL_EX=0` for scratch floats and that tag bits live in the high bits of one byte.
- Study notes: the comments explain the expected exception-entry prologue/epilogue and are necessary to understand why many routines access “user” registers through memory instead of live registers.
