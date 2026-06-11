# Research: sources/binutils-gdb/gas/config/tc-tilegx.c

Source group: `group-000203-ef17a0915e82`
Grouped report: `Docs/researches/groups/group-000203-ef17a0915e82_research.md`

## `sources/binutils-gdb/gas/config/tc-tilegx.c`

Purpose: TILE-Gx GAS backend. It handles option parsing for 32/64-bit and endianness, register/operator parsing, instruction bundle formation, operand encoding, relocation setup/application, alignment filling, and minimal DWARF CFI integration.

- Important symbols/config:
  - Output mode: `tilegx_arch_size`, `tilegx_target_format`, `target_big_endian`, `tilegx_cie_data_alignment`.
  - Expression operators: `O_hw0..O_hw3`, `_last`, `_got`, `_tls_*`, `_plt`, and helper `special_operator_hash`.
  - Bundle assembly state: `inside_bundle`, `current_bundle[]`, `current_bundle_index`, `bundle_templates[]`.
  - Register-policy toggles: `require_canonical_reg_names`, `allow_suspicious_bundles`, plus `main_reg_hash` with canonical/noncanonical flag encoding.
  - Core assembly functions: `parse_operands`, `emit_tilegx_instruction`, `tilegx_flush_bundle`, `md_assemble`, `md_apply_fix`.

- Dependencies:
  - GAS core, frag/fix APIs, and DWARF helpers.
  - TILE-Gx ELF and opcode descriptions from `elf/tilegx.h` and `opcode/tilegx.h`.
  - Hash-table helpers for mnemonic/register/operator lookup.

- Integration role:
  - Converts textual instructions into fixed-size 8-byte bundles, selecting legal pipeline templates and inserting `fnop`/`nop` padding when required.
  - Emits relocations for operand expressions that cannot be resolved immediately, including many TLS/GOT/PLT forms.
  - Uses `tc_fix_data` to stash a pointer to the exact `tilegx_operand`, letting `md_apply_fix` write bits back into already-emitted bundles.

- Risks:
  - Bundling legality is partly policy-controlled; `.allow_suspicious_bundles` suppresses hazards that otherwise protect against undefined or dangerous dual writes.
  - Operator handling uses a wrapper-symbol hack (`X_md`) to preserve subexpressions through parsing; fragile if expression internals change.
  - `insert_operand` range checks after right-shifting; relocation semantics and signedness must stay aligned with opcode metadata.
  - `tilegx_fix_adjustable` forbids section-symbol rewriting for globals/weak symbols, so relocation behavior differs from simpler backends.

- Study notes:
  - Start with `tilegx_flush_bundle`; it centralizes packet-template selection, hazard checks, emission, and DWARF stepping.
  - Compare `tilegx_parse_name`, `emit_tilegx_instruction`, and `md_apply_fix` to see the full lifecycle of special operators like `hw0()` and TLS forms.
  - `tilegx_handle_align` shows alignment is expressed in whole bundles, with NOP bundles used as fill.
