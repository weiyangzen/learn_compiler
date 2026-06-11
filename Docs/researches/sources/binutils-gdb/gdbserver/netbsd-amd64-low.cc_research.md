# Research: sources/binutils-gdb/gdbserver/netbsd-amd64-low.cc

Source group: `group-000409-30d614488096`
Grouped report: `Docs/researches/groups/group-000409-30d614488096_research.md`

## `sources/binutils-gdb/gdbserver/netbsd-amd64-low.cc`
- Purpose: NetBSD/amd64 core-register mapping and target-description setup.
- Important symbols/configuration: local enum `netbsd_x86_64_gdb_regnum` mirrors regcache numbering through GP, x87, XMM/YMM/AVX512 placeholders, PKRU, FSBASE/GSBASE; `netbsd_x86_64_fill_gregset`/`store_gregset` move only GP/segment regs; tdesc is built with `amd64_create_target_description(X86_XSTATE_SSE_MASK, false, false, false)`.
- Dependencies: `netbsd-low.h`, `gdbsupport/x86-xstate.h`, `arch/amd64.h`, `x86-tdesc.h`, `tdesc.h`.
- Integration role: supplies the NetBSD generic backend with amd64 register layout and expedited register selection (`amd64_expedite_regs`).
- Risks: the local register-number enum spans more state than this file actually fetches/stores; extra architectural state relies on the tdesc but is not transported here.
- Study notes: compare with Linux x86 backend to see how minimal the NetBSD regset handling currently is.
