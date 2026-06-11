# Research: sources/bpf-next/arch/xtensa/variants/csp/include/variant/tie.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/variants/csp/include/variant/tie.h`
- Purpose: declarative description of optional/TIE save areas for `csp`.
- Important symbols/config: one coprocessor slot exists (`XTIOP` at CP7) but has zero save area; non-coprocessor save area is `36` bytes and lists 9 registers (`threadptr`, accumulators, `br`, `scompare1`, `m0..m3`); total optional-state save area is `48` bytes.
- Dependencies: paired with `tie-asm.h` and higher-level save-area tooling/debug metadata.
- Integration role: provides structured register metadata for save/restore codegen, debugging, and ABI-aware context preservation.
- Study note: `XCHAL_BYTE0_FORMAT_LENGTHS` includes full byte-length decoding table, relevant to disassembly/tooling.
