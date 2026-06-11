# Research: sources/binutils-gdb/gdb/i387-tdep.h

Source group: `group-000319-ddac29364462`
Grouped report: `Docs/researches/groups/group-000319-ddac29364462_research.md`

## `sources/binutils-gdb/gdb/i387-tdep.h`
- Purpose: public interface and register-numbering macros for the i387/x87, SSE, AVX, AVX512, and PKRU support implemented in `i387-tdep.c`.
- Important symbols/configuration: register-derivation macros such as `I387_ST0_REGNUM`, `I387_FCTRL_REGNUM`, `I387_XMM0_REGNUM`, `I387_MXCSR_REGNUM`, `I387_YMM16H_REGNUM`, `I387_ZMMENDH_REGNUM`, `I387_PKEYSEND_REGNUM`; size constants `I387_SIZEOF_FSAVE` and `I387_SIZEOF_FXSAVE`.
- Exported APIs cover float-state printing, typed register conversion, FSAVE/FXSAVE/XSAVE supply/collect paths, XSAVE layout discovery/fallback, lazy-state bit extraction, and return-value stack preparation.
- Dependencies: forward declarations for `gdbarch`, `frame_info_ptr`, `regcache`, `type`, `ui_file`, and `x86_xsave_layout`; it relies on `i386_gdbarch_tdep` fields being populated consistently.
- Integration role: gives the rest of GDB a stable macro layer over architecture-dependent register placement, so higher-level code can reason in terms of semantic register classes instead of hardcoded numbers.
- Risks: most behavior is macro-derived from `tdep`, so incorrect `tdep` initialization propagates widely; several macros assume optional register families exist and are contiguous.
- Study notes: use this header together with `i386-tdep.h` to decode the register ranges seen in the XSAVE/FXSAVE logic. It is primarily an indexing/ABI contract, not business logic.
