# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/bitfield.h

Source group: `group-002638-db78b025c8aa`
Grouped report: `Docs/researches/groups/group-002638-db78b025c8aa_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/bitfield.h`
Purpose: low-level register/DMA bitfield manipulation framework for Falcon-era hardware, abstracting 32/64/128-bit little-endian register layouts.

Important symbols/configuration:
- Types:
  - `ef4_dword_t`, `ef4_qword_t`, `ef4_oword_t`: little-endian 32/64/128-bit container unions.
- Field metadata helpers:
  - `EF4_LOW_BIT`, `EF4_WIDTH`, `EF4_HIGH_BIT`, `EF4_MASK32`, `EF4_MASK64`.
- Extraction helpers:
  - `EF4_EXTRACT_*`, `EF4_*WORD_FIELD*`, zero/all-ones predicates.
- Construction/population helpers:
  - `EF4_INSERT_*`, `EF4_POPULATE_*`, `EF4_ZERO_*`, `EF4_SET_*`.
- Architecture-sensitive aliases use `BITS_PER_LONG` to prefer 64-bit or 32-bit operations.
- `DMA_ADDR_T_WIDTH` and `EF4_DMA_TYPE_WIDTH(width)` avoid undefined/overflowing shifts when DMA addresses are narrower than field widths.

Dependencies:
- Relies on Linux endian types/macros (`__le32`, `__le64`, `cpu_to_le*`, `le*_to_cpu`) and kernel integer typedefs.
- Intended for use by register-definition headers and NIC access code.

Integration role:
- Core binary-tooling/ABI-adjacent infrastructure: this is the main way the driver encodes and decodes device register fields and DMA descriptors without native 128-bit arithmetic.
- Centralizes endian correctness and field packing semantics across the Falcon driver.

Risks:
- Macro-heavy design is powerful but brittle: wrong field metadata silently corrupts hardware programming.
- Width-dependent shifts and mask generation are carefully guarded, but callers still need valid field definitions.
- The API assumes little-endian hardware layout; misuse on host-endian data would be wrong.

Study notes:
- This header is worth understanding early because many Falcon register definitions and descriptor operations will be expressed through these macros rather than explicit bit arithmetic.
- Track how specific register field names define `*_LBN`/`*_WIDTH`; this header turns those constants into actual encode/decode logic.
