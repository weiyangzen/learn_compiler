# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/sme-inst.h

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/sme-inst.h`
- Purpose: compatibility macro layer for SME/FPMR/ZA/ZT instructions that may not be accepted directly by older assemblers.
- Important symbols: `REG_FPMR`, `rdsvl`, `smstop`, `smstart_za`, `smstart_sm`, `_ldr_za`, `_str_za`, `_ldr_zt`, `_str_zt`.
- Dependencies: included by assembly tests needing SME raw encodings.
- Integration role: central binary-tooling shim letting selftests encode emerging arm64 SME instructions regardless of toolchain support.
- Risks/study notes: exact instruction encodings are critical; any mismatch breaks multiple binaries. This file is one of the key ABI/toolchain adaptation points in the subset.
