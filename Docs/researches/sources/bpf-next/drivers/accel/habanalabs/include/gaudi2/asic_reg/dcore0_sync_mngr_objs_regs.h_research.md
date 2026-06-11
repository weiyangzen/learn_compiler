# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h/chunk-310b02182788-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h/chunk-310b02182788-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h/chunk-310b02182788-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h/chunk-310b02182788-00004-of-00005_research.md` |
| 5 | 1048576-1256314 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h/chunk-310b02182788-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-310b02182788-00001-of-00005`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`

Partial, auto-generated register-definition header for the Gaudi2 `DCORE0_SYNC_MNGR_OBJS` block. The visible content is entirely preprocessor constants mapping `SOB_OBJ_<n>` names to MMIO addresses, intended for driver code that programs or polls sync-manager “SOB” objects without hardcoding raw offsets.

Important symbols/configuration:
- Include guard: `ASIC_REG_DCORE0_SYNC_MNGR_OBJS_REGS_H_`
- Block annotation: `DCORE0_SYNC_MNGR_OBJS` with prototype tag `SOB_OBJS`
- Register macros follow a strict pattern:
  - `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_0 0x4100000`
  - `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_1 0x4100004`
  - ...
  - visible range continues contiguously through at least `SOB_OBJ_4690 0x4104948`
- The address stride is uniformly `0x4`, so the visible chunk represents a dense array-like register bank.

Dependencies and integration role:
- No code-level dependencies beyond C preprocessing; this header is a leaf register map.
- It is meant to be included by Gaudi2/Habanalabs driver code that performs MMIO reads/writes against the DCORE0 sync manager.
- The long explicit macro list suggests these names are part of a generated ASIC ABI surface: other driver code likely indexes specific SOB object registers by symbolic macro rather than computing addresses inline.

Risks:
- Because it is auto-generated and explicitly marked “DO NOT EDIT,” manual fixes here are fragile and likely to be overwritten.
- Consumers can easily misuse the bank if they assume bounds not guaranteed by the currently visible chunk; this chunk is truncated mid-definition (`SOB_OBJ_4691`), so total register count is not knowable from the prompt alone.
- Large flat macro sets are error-prone for human review; validation should rely on generator/source-of-truth, not hand inspection.

Study notes:
- Treat this as hardware address metadata, not logic.
- The key fact to retain is the naming/address formula: `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_n = 0x4100000 + 4*n` for the visible range.
- If researching behavior, the next useful files would be the MMIO access sites that include this header, since this file itself contains no semantics beyond register naming.

### Chunk 2: `chunk-310b02182788-00002-of-00005`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`

This chunk is a generated MMIO register map fragment for Gaudi2 `dcore0` sync-manager objects. It is almost entirely preprocessor constants mapping symbolic register names to fixed hardware addresses.

`mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_4692` through `mmDCORE0_SYNC_MNGR_OBJS_SOB_OBJ_8191` form a dense, contiguous register bank with a uniform `+0x4` stride, starting at `0x4104950` and continuing through `0x4107FFC`. That pattern strongly indicates an indexed array of per-object registers rather than individually hand-authored definitions. Immediately after that, `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_0` begins at `0x4108000` and continues sequentially; the `ADDRL` suffix indicates these are the low 32-bit halves of monitor payload address registers. The chunk ends mid-definition at `MON_PAY_...`, so the monitor table continues beyond the visible excerpt.

Dependencies and integration role are purely structural in this chunk: driver code elsewhere will include this header and feed these constants into MMIO read/write helpers when programming Gaudi2 synchronization hardware. There is no logic, validation, or typing here, so correctness depends entirely on callers selecting the right constant and pairing related registers correctly. Main risks are off-by-one index use, silent misuse of the wrong register family, and brittleness if firmware/ASIC revisions ever change the map. Study notes: treat this file as an ABI surface for hardware addresses; the useful mental model is “contiguous register arrays exposed as macros,” not “business logic.” The stray leading `494C` and truncated ending confirm this is only a partial view, so semantic meaning for the monitor payload block cannot be completed from this chunk alone.

### Chunk 3: `chunk-310b02182788-00003-of-00005`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`

This chunk is a generated-style MMIO register map fragment for Gaudi2 `DCORE0_SYNC_MNGR_OBJS`, specifically the `MON_PAY_*` register families. It exposes absolute addresses as preprocessor macros, not logic. The visible portion covers:
- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRL_*`: low 32-bit address words, visible from `_1085` through `_2047` (with a truncated boundary line for `_1084`).
- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_ADDRH_*`: high 32-bit address words, visible from `_0` through `_2047`.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_*`: payload data words, visible from `_0` through `_1272`, ending mid-definition.

Important symbols/configuration:
- Every macro maps to a fixed physical register offset.
- Address progression is strictly contiguous with `+0x4` stride, e.g. `ADDRH_0 = 0x410A000`, `ADDRH_1 = 0x410A004`.
- Naming strongly indicates a banked monitor-payload structure with split low/high address halves plus a data register bank.
- This is ABI-relevant hardware description data: changing values or indices would change driver-to-ASIC register binding.

Dependencies and integration role:
- Compile-time dependency only: consumers include this header to program/read hardware registers.
- No functions, types, or control flow are present here; integration happens entirely through external driver code that uses these macros for MMIO access.
- The split `ADDRL`/`ADDRH` families suggest consumer code assembles 64-bit addresses from paired 32-bit registers, then uses `DATA_*` registers as associated payload storage.

Risks:
- Chunk starts and ends mid-stream, so completeness cannot be verified from this view alone.
- The initial bare `ADDRL_1084 0x41090F0` line appears truncated or malformed at the chunk boundary; do not treat it as representative formatting for the full file.
- Large untyped macro banks are prone to off-by-one and wrong-family indexing bugs in consuming code.
- Because these are raw numeric defines, there is no bounds checking or structural grouping enforced by the compiler.

Study notes:
- Treat this file as generated register metadata, not handwritten logic.
- When reviewing consumers, look for indexed access patterns across `0..2047` and for explicit pairing of `ADDRL_n` with `ADDRH_n`.
- For tooling or audits, the key invariant in this chunk is the monotonic 4-byte stride and aligned family ranges; any deviation elsewhere in the file would be suspicious.

### Chunk 4: `chunk-310b02182788-00004-of-00005`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h`

This chunk is a pure register-offset header for Gaudi2 `DCORE0` sync-manager monitor objects. It contains no logic, structs, or bitfield metadata; its role is to give low-level driver code stable symbolic names for MMIO addresses.

- Purpose: map monitor-related hardware registers to fixed 32-bit offsets through preprocessor macros. This is ABI-critical hardware description data rather than executable code.
- Important symbols visible:
  - `mmDCORE0_SYNC_MNGR_OBJS_MON_PAY_DATA_1273` through `_2047`, spaced by `0x4`. From the visible pattern, this bank appears table-like; the shown addresses run `0x410D3E4` to `0x410DFFC`, which implies a likely base of `0x410C000` if the same stride held for earlier unseen entries.
  - `mmDCORE0_SYNC_MNGR_OBJS_MON_ARM_0` through `_2047`, exactly contiguous from `0x410E000` to `0x410FFFC` with `0x4` stride.
  - `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_0` upward, starting at `0x4110000` with `0x4` stride; this chunk reaches `_1734` at `0x4111B18` and then truncates.
- Dependencies: only the C preprocessor is visible here. The practical dependency is on surrounding driver code that performs MMIO reads/writes using these symbolic offsets.
- Integration role: this header is the address vocabulary for Gaudi2 monitor programming. Other driver paths will include it to arm monitors, load payload data, and program monitor configuration registers without hardcoding raw hex offsets.
- Risks:
  - Hardware/firmware mismatch here would silently target the wrong registers.
  - The flat macro-per-index style is generation-friendly but hard to audit manually for missing or duplicated entries.
  - No semantic comments or bit definitions are present, so meaning must come from other code or spec material.
  - Because this is a partial chunk, the full extent of the `MON_CONFIG_*` bank is not visible and earlier `MON_PAY_DATA_*` entries are missing.
- Study notes:
  - Treat each family as a dense indexed register table with formula `base + index * 4`.
  - The visible bank boundaries line up tightly: `MON_PAY_DATA_2047` ends at `0x410DFFC`, `MON_ARM_0` starts at `0x410E000`; `MON_ARM_2047` ends at `0x410FFFC`, `MON_CONFIG_0` starts at `0x4110000`.
  - Since this file is all offsets, the useful next step in code study is to find call sites that read/write `MON_PAY_DATA`, `MON_ARM`, and `MON_CONFIG` to recover actual monitor programming flow.

### Chunk 5: `chunk-310b02182788-00005-of-00005`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_regs.h` (chunk)

**Purpose**  
This chunk is a pure register-map header for Gaudi2 `DCORE0_SYNC_MNGR_OBJS`. It exposes MMIO offsets as preprocessor macros, so driver code can address sync-manager object registers by symbolic name instead of hardcoded constants.

**Important symbols / layout visible here**  
- `mmDCORE0_SYNC_MNGR_OBJS_MON_CONFIG_1736` through `_2047`
  - Contiguous 32-bit spaced offsets from `0x4111B20` to `0x4111FFC`.
  - The chunk starts mid-series; the orphan line `1735 0x4111B1C` indicates truncation of the preceding macro.
- `mmDCORE0_SYNC_MNGR_OBJS_MON_STATUS_0` through `_2047`
  - Contiguous block from `0x4112000` to `0x4113FFC`.
  - Strong signal that there are 2048 monitor status registers, one per monitor/object slot.
- `mmDCORE0_SYNC_MNGR_OBJS_SM_SEC_0` through `_639`
  - Contiguous block from `0x4114000` to `0x41149FC`.
- `mmDCORE0_SYNC_MNGR_OBJS_SM_PRIV_0` through `_639`
  - Contiguous block from `0x4115000` to `0x41159FC`.
- Ends with include guard close:
  - `#endif /* ASIC_REG_DCORE0_SYNC_MNGR_OBJS_REGS_H_ */`

**Dependencies**  
- No runtime logic, types, or inline helpers in this chunk.
- Depends only on C preprocessor inclusion.
- Operationally depends on other driver code to perform MMIO read/write using these offsets.

**Integration role**  
- This file is ABI-adjacent hardware description data for the Habanalabs kernel driver.
- Likely consumed by low-level sync-manager programming paths, monitor setup/status polling, and security/privilege configuration logic for object slots.
- The regular address spacing suggests code may index these macros conceptually as arrayed hardware resources even though this header expands them individually.

**Risks**  
- High maintenance risk from massive generated repetition: off-by-one mistakes or generation bugs are hard to spot manually.
- Misusing `MON_CONFIG_*` vs `MON_STATUS_*` would compile cleanly but hit the wrong register block.
- `SM_SEC_*` and `SM_PRIV_*` likely control access attributes; writing the wrong offset could create subtle privilege/security faults.
- The chunk provides addresses only, with no field definitions or semantics, so correct bit programming must come from other headers or code not shown here.

**Study notes**  
- Treat this as generated silicon metadata, not hand-authored logic.
- The key thing to retain is the block structure:
  - `MON_CONFIG`: tail of a 2048-entry config array.
  - `MON_STATUS`: full 2048-entry status array.
  - `SM_SEC` / `SM_PRIV`: two 640-entry policy/control arrays.
- If reading surrounding driver code, look for loops over monitor/object indices and for helper macros/functions that convert an index into one of these register families.
