# Research: sources/bpf-next/arch/xtensa/variants/test_kc705_hifi/include/variant/tie.h

Source group: `group-000960-08d1b3e6b996`
Grouped report: `Docs/researches/groups/group-000960-08d1b3e6b996_research.md`

## `sources/bpf-next/arch/xtensa/variants/test_kc705_hifi/include/variant/tie.h`
C-side metadata companion to `tie-asm.h`. It describes coprocessor presence and the exact shape of save areas for optional/TIE state, enabling generic code/debug tooling to reason about context layout.

Important symbols:
- Coprocessor inventory: `XCHAL_CP_NUM=2`, `XCHAL_CP_MASK=0x82`, with CP1=`AudioEngineLX` and CP7=`XTIOP`.
- Save-area sizing: `XCHAL_CP1_SA_SIZE=184`, `XCHAL_NCP_SA_SIZE=36`, `XCHAL_TOTAL_SA_SIZE=240`, alignment 8.
- Register inventory macros: `XCHAL_NCP_SA_LIST(s)` and `XCHAL_CP1_SA_LIST(s)` enumerate every saved register with ABI kind, type, alignment, encoded debug number, register number, and bit width.
- Instruction-format tables: `XCHAL_OP0_FORMAT_LENGTHS` and `XCHAL_BYTE0_FORMAT_LENGTHS` describe instruction length decoding.

Dependencies/integration:
- Intended for HAL/kernel code that defines `XCHAL_SA_REG(...)` and expands the lists into tables or save logic.
- Must stay aligned with `tie-asm.h` actual store/load ordering and sizes.

Risks/study notes:
- CP7 exists logically but has zero save area here; that means code must not assume all configured CP IDs need context storage.
- `XCHAL_CP1_SA_NUM=26` matches a large HiFi3-style state footprint; this is materially different from the smaller HiFi2 variant below.
- The register descriptors are useful for debugging tools and for auditing ABI drift across variants.
