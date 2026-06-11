# Research: sources/binutils-gdb/sim/frv/registers.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/sim/frv/registers.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/registers.c/chunk-d9469ee86268-00001-of-00002_research.md` |
| 2 | 262144-334313 | `Docs/researches/chunks/sources/binutils-gdb/sim/frv/registers.c/chunk-d9469ee86268-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d9469ee86268-00001-of-00002`

## `sources/binutils-gdb/sim/frv/registers.c` (chunk `chunk-d9469ee86268-00001-of-00002`)

**Purpose**
This chunk is the FR-V simulator’s register-description database. It defines large static `FRV_SPR_CONTROL_INFO` tables for the generic FRV architecture and specific machine variants (`fr500`, `fr550`, `fr400`). The tables appear to model special-purpose register layout, reset/initial state, bit masks, implementation status, and privilege level for simulator register access/control.

**Important symbols / configuration**
- `IMPL`, `SUP`, `USER`: small flag macros used in every register descriptor.
- `RESERVED`: canonical initializer for unimplemented/reserved SPR slots; it sets the entry to zeroed values plus `!IMPL` and `USER`.
- `frv_spr[]`: “all registers and all features enabled” baseline definition for the general FRV architecture.
- `fr500_spr[]`, `fr550_spr[]`, `fr400_spr[]`: per-core override tables reflecting each LSI’s implemented subset and different control/reset masks.
- Preprocessor setup:
  - `#include "defs.h"` must come first.
  - `#define WANT_CPU` and `#define WANT_CPU_FRVBF` likely select simulator CPU declarations before `sim-main.h`.

**Dependencies**
- `defs.h`, `sim-main.h`: simulator-internal definitions; `FRV_SPR_CONTROL_INFO` comes from these headers or their includes.
- `bfd.h`: ties this code to binutils/BFD infrastructure, even though no direct BFD use is visible in this chunk.
- `stdlib.h`: included but not used in the visible portion.

**Integration role**
- This file is a central ABI/modeling source for FR-V SPR behavior in the simulator.
- Comments and data organization show that SPR numbers are positional: array index corresponds to architectural SPR number, so consumers can index directly by register ID.
- Variant tables encode architectural feature gating by replacing unsupported registers with `RESERVED`, rather than by sparse lookup logic.
- The visible register groups include privileged/core state (`PSR`, `PCSR`, `BPCSR`, `TBR`, `BPSR`, `HSR0`), link/control (`CCR`, `CCCR`, `LR`, `LCR`, `ISR`), exception state (`EPCR*`, `ESR*`, `EIR*`, `ESFR*`), floating-point/media state (`FSR*`, `FQ*`, `MSR*`, `MQ*`), accumulators (`ACC*`, `ACCG*`), memory-watch/address-match registers (`IAMLR*`, `IAMPR*`, `DAMLR*`, `DAMPR*`, `AMCR`), and debug/coprocessor blocks (`DCR`, `BRR`, `IBAR*`, `DBAR*`, `DBDR*`, `DBMR*`, `CP*`).

**Variant-specific observations**
- `frv_spr[]` is the broadest table: many large register banks are fully present.
- `fr500_spr[]` aggressively marks many banks unimplemented:
  - only selected `EPCR`, `ESR`, `FSR0`, low `ACC`/`ACCG`, limited debug and address-match registers remain active.
- `fr550_spr[]` differs from `fr500` in several control words and a somewhat different implemented subset:
  - e.g. different `ISR`, `FSR0`, `MSR0`, `AMCR`, `IHSR8`, and different exception register availability.
- `fr400_spr[]` is even more reduced:
  - no floating-point/control banks, very limited exception/debug support, only a few accumulators, and selective `IACC0H/IACC0L` presence.
- These tables are not derived programmatically; each machine definition is hand-enumerated.

**Risks**
- High maintenance risk: the file is massive, repetitive, and index-sensitive. A single missing/extra initializer would silently shift all later SPR numbers.
- Architecture drift risk: comments mention LSIs and implementation details, but correctness depends on these literal masks staying synchronized with hardware specs.
- Review difficulty: many values are hex literals without named bit fields, so semantic validation is hard.
- `RESERVED` uses `USER` privilege for unimplemented registers; if callers fail to check the implementation flag first, privilege alone could be misleading.
- Because the tables are duplicated per variant instead of layered/delta-based, fixes must often be made in multiple places.

**Study notes**
- Read this file as a register-number map first, not as ordinary executable code.
- The most useful pattern is: “array index == SPR number; comment == register name”.
- For reverse engineering semantics, compare the same register across `frv_spr`, `fr500_spr`, `fr550_spr`, and `fr400_spr` to see which fields vary by machine.
- The four leading hex fields in each entry likely represent register control/reset/mask metadata, but the exact field meanings are not visible in this chunk and should be confirmed from the `FRV_SPR_CONTROL_INFO` definition.

### Chunk 2: `chunk-d9469ee86268-00002-of-00002`

## `sources/binutils-gdb/sim/frv/registers.c`

This chunk is the back half of FR-V simulator register metadata and the runtime helpers that apply it. The dominant artifact is `fr450_spr[]`, a `FRV_SPR_CONTROL_INFO` table describing the FR450 special-purpose register map: implemented vs reserved SPR slots, per-register masks/defaults, and privilege class (`SUP`/`USER`). The table is intentionally sparse and uses many `RESERVED` placeholders so array index equals architectural SPR number. Visible implemented groups include core control/status registers (`PSR`, `PCSR`, `BPCSR`, `TBR`, `BPSR`, `HSR0`, `CCR`, `CCCR`, `LR`, `LCR`, `ISR`), exception/debug state (`EPCR0`, `ESR0`, `ESR14`, `ESFR1`, `EAR0`, `EAR15`, `DCR`, `BRR`, `NMAR`, `BTBR`, `IBAR*`, `DBAR*`, `DBDR*`, `DBMR*`), memory/translation controls (`IAMLR*`, `IAMPR*`, `DAMLR*`, `DAMPR*`, `IAMVR1`, `DAMVR1`, `CXNR`, `TTBR`, `TPLR`, `TPPR`, `TPXR`), timers, and accumulator/guard banks (`ACC0-3`, `ACC8-11`, `ACCG0-3`, `ACCG8-11`). Comments note FR450-specific architectural quirks, especially partially implemented accumulator banks.

Runtime integration is handled by `frv_register_control_init`, `frv_initialize_spr`, and `frv_reset_spr`. `frv_register_control_init` chooses the active SPR table from `mach` (`bfd_mach_fr400/fr450/fr500/fr550/frv/frvsimple`) and guards table integrity with `sizeof(...) == FRV_MAX_SPR * sizeof(*table)` abort checks; this is a critical invariant because all later accesses assume dense SPR-number indexing. `frv_initialize_spr` performs power-on style initialization by temporarily clearing each register’s `read_only_mask`, writing `init_value` with `SET_H_SPR`, and restoring the mask; `PSR` is handled last after forcing `CPU(h_psr_s)=1` to avoid privilege-transition side effects. `frv_reset_spr` performs masked software reset semantics using `reset_mask/reset_value`, preserves old `PSR.S`, forces supervisor mode during the reset loop, then restores the saved supervisor bit into `PSR.PS`. These functions depend on simulator CPU/state macros (`SIM_CPU`, `SIM_DESC`, `CPU_REGISTER_CONTROL`, `CPU_STATE`, `STATE_ARCHITECTURE`, `GET_H_SPR`, `SET_H_SPR`, `GET_H_PSR_S`, `SET_H_PSR_PS`, `CPU_PC_GET`) and simulator abort/exception plumbing.

The remaining helpers enforce accessibility and model machine-specific fault behavior. `frv_check_spr_read_access` and `frv_check_spr_write_access` consult the selected SPR table and queue either register exceptions or program interrupts depending on `mach`, implementation status, accumulator special cases, and supervisor privilege. `frv_fr_registers_available` / `frv_gr_registers_available` decode `HSR0` bank-enable bits (`GET_HSR0_FRN/FRHE/FRLE`, `GET_HSR0_GRN/GRHE/GRLE`) into hi/lo availability, and `frv_check_register_access` converts unavailability into either `FRV_ILLEGAL_INSTRUCTION` or `FRV_REC_UNIMPLEMENTED` depending on CPU family; `frv_check_gr_access` and `frv_check_fr_access` are thin wrappers around that logic. Main risks are maintenance and silent misindexing in the huge hand-authored tables, plus subtle reset/privilege bugs if mask fields or machine-specific exception rules drift from the architecture spec. Study notes: trace how `FRV_SPR_CONTROL_INFO` fields are declared earlier in the file/header, inspect the `RESERVED` macro expansion, and follow `SET_H_SPR`/`GET_HSR0_*` implementations to understand how metadata-driven rules become simulator-visible behavior.
