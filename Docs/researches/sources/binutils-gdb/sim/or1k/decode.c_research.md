# Research: sources/binutils-gdb/sim/or1k/decode.c

Source group: `group-000633-e43abdb75947`
Grouped report: `Docs/researches/groups/group-000633-e43abdb75947_research.md`

## `sources/binutils-gdb/sim/or1k/decode.c`
- Purpose: machine-generated OR1K simulator decoder for `or1k32bf`. It builds per-instruction descriptor metadata, classifies a 32-bit instruction word into an `OR1K32BF_INSN_TYPE`, and extracts operand fields into `ARGBUF` for later semantic execution.
- Important symbols: `or1k32bf_insn_data` is the static `IDESC` table; `or1k32bf_insn_sem[]` maps logical instructions to semantic format enums; `init_idesc` populates `IDESC` entries from CGEN tables; `or1k32bf_init_idesc_table` initializes all entries to invalid then overlays real instructions; `or1k32bf_decode` performs opcode matching and per-format field extraction.
- Decode structure: the main decoder computes `val0` from scattered opcode bits and uses a large `switch` with mask checks on `entire_insn` for disambiguation. Success paths set `itype` and `goto` a format-specific extraction block; failures fall back to `OR1K32BF_INSN_X_INVALID` and `sfmt_empty`.
- Extraction behavior: each `extract_sfmt_*` block writes decoded operands into the corresponding `abuf->fields.*` union member and emits `CGEN_TRACE_EXTRACT`. Common patterns include PC-relative branch target formation (`disp26 * 4 + pc`), signed/unsigned 16-bit immediates, split immediate reassembly for `mtspr`/stores, and doubled-register reconstruction for `D32` FP formats via extra offset bits.
- Dependencies: tightly coupled to CGEN/runtime infrastructure from `sim-main.h`, `sim-assert.h`, `cgen-mem.h`, `cgen-ops.h`, plus macros/types such as `SIM_CPU`, `IDESC`, `CGEN_CPU_INSN_TABLE`, `CGEN_INSN_ATTRS`, `EXTRACT_LSB0_{UINT,SINT}`, `MODEL_TIMING`, `ARGBUF`, and tracing/profile hooks.
- Integration role: this is the front end between fetched instruction bits and semantic execution. The returned `IDESC` selects semantic handlers elsewhere, while populated `ARGBUF` carries operands into full/fast execution paths.
- Risks: generated code is not maintainable by hand; enum/table ordering must stay synchronized with `decode.h`; mask/bitfield mistakes would silently misdecode; branch/address calculations depend on exact PC and sign-extension rules; split-immediate and D32 register reconstruction are easy places for ISA mismatches.
- Study notes: read this with `decode.h` beside it to map enum values to formats. The repeated reuse of shared formats (`l_sll`, `l_mfspr`, `l_lwz`, etc.) shows where different instructions intentionally share operand layouts.
