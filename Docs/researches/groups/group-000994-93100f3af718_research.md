## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_0_regs.h`
- Purpose: auto-generated register map for Gaudi `NIF_RTR_CTRL_0`; it exposes only `#define`d MMIO addresses, not field layouts or helper logic.
- Important symbols/configuration: `PERM_SEL`; `HBM_POLY_H3_0..27` and `SRAM_POLY_H3_0..14`; scrambling/rate-limit controls (`SCRAM_*`, `RL_*`); end-to-end sizing/counters (`E2E_*`); non-linear mapping tables (`NL_*`); access-range programming (`RANGE_SEC_*`, `RANGE_PRIV_*`, `*_HIT_*`); RGL tuning/state (`RGL_*`).
- Dependencies: plain C preprocessor include guard plus external code that knows register bitfields and performs MMIO writes/reads. This header alone does not describe semantics beyond names and absolute addresses.
- Integration role: provides the binary-stable address contract for RTR controller instance 0, covering roughly `0x386108` through `0x386CBC`. The naming suggests one complete block for permissioning, address remap/scrambling, telemetry, and range enforcement.
- Risks/study notes: no per-bit masks means callers must pair this with other register metadata; wrong include or wrong instance number would silently target another hardware block; because it is auto-generated, edits must happen at the generator/source, not here. Useful pattern: compare families across sibling headers, since offsets are identical and only the base block changes.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_1_regs.h`
- Purpose: same auto-generated register-address header for `NIF_RTR_CTRL_1`, i.e. RTR controller instance 1.
- Important symbols/configuration: same families as instance 0, with instance-local absolute addresses starting at `mmNIF_RTR_CTRL_1_PERM_SEL 0x396108`; notable grouped areas are `HBM_POLY_H3_*`, `SRAM_POLY_H3_*`, `RL_*`, `E2E_*`, `NL_*`, `RANGE_SEC_*`, `RANGE_PRIV_*`, and `RGL_*`.
- Dependencies: consumers must already know field encodings and access ordering; this file contributes address constants only.
- Integration role: instance-specific address map for the second RTR block, spanning about `0x396108` to `0x396CBC`. It preserves the same offset schema as `_0`, implying a replicated hardware block layout.
- Risks/study notes: easiest failure mode is using `_1` constants when programming another controller. Since there are many numbered arrays (`*_0..15`, `*_0..27`), off-by-one mistakes are plausible. Study by aligning names with `_0`; only the high address prefix changes by `0x100000`.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_2_regs.h`
- Purpose: register define header for `NIF_RTR_CTRL_2`, again auto-generated and intended as a machine-readable MMIO map.
- Important symbols/configuration: base starts at `0x3A6108`; same control domains appear: permission select, HBM/SRAM polynomial tables, HBM/PCI/SRAM rate limiting and timeouts, E2E read/write counters, non-linear HBM/SRAM selection and offsets, secure/private AW and AR ranges, and RGL latency/token/bank/watchdog controls.
- Dependencies: include guard plus external driver code for actual register access and any bitfield packing/unpacking.
- Integration role: defines the third replicated RTR control block’s address surface; identical symbol structure to `_0`/`_1` makes it suitable for per-instance selection in shared code paths.
- Risks/study notes: this file is ABI-relevant because the absolute addresses are the hardware contract. There is no type safety around instance selection or channel/index numbering. The strong regularity across files suggests generation from a template; debugging should focus on offset families rather than individual defines first.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_3_regs.h`
- Purpose: auto-generated MMIO register address list for `NIF_RTR_CTRL_3`.
- Important symbols/configuration: `PERM_SEL` at `0x3B6108`; large table groups for `HBM_POLY_H3_*` and `SRAM_POLY_H3_*`; data-path controls via `SCRAM_*`, `RL_*`, `E2E_*`; routing/remap tables via `NL_*`; protection windows via `RANGE_SEC_*` and `RANGE_PRIV_*`; performance/governance via `RGL_*`.
- Dependencies: relies on surrounding Gaudi driver code to interpret these names and to provide low-level register I/O.
- Integration role: fourth RTR controller block definition with the same offset map as earlier instances, enabling shared code to swap only the register namespace/base.
- Risks/study notes: because only absolute addresses are present, reviewers cannot verify field widths or valid value ranges here. The `_AW` and `_AR` suffix split is important: write-address and read-address protection tables are separate and easy to confuse when auditing access-control setup.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_4_regs.h`
- Purpose: generated register constants for `NIF_RTR_CTRL_4`.
- Important symbols/configuration: base region begins at `0x3C6108`; same repeated functional buckets remain visible: permutation/selection, polynomial tables, scramble and rate-limit registers, end-to-end transfer counters, non-linear bank/offset selectors, secure/private range base+mask pairs for both AW/AR, hit indicators, and RGL parameters.
- Dependencies: pure preprocessor constants; meaningful use requires companion code with MMIO primitives and bitfield definitions.
- Integration role: instance 4’s hardware address catalog, likely used anywhere software needs compile-time constants instead of computed bases. The consistent structure across headers makes it part of a multi-instance replicated register ABI.
- Risks/study notes: huge flat define lists are hard to manually audit; one mislabeled symbol would be hard to spot. For study, track the file as “same offsets, new base” and focus on the semantic grouping of names rather than memorizing individual addresses.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_5_regs.h`
- Purpose: same style header for `NIF_RTR_CTRL_5`, exporting register addresses for a fifth replicated RTR control unit.
- Important symbols/configuration: starts with `PERM_SEL 0x3D6108`; includes identical arrays/ranges for `HBM_POLY_H3_*`, `SRAM_POLY_H3_*`, `RL_*`, `E2E_*`, `NL_*`, `RANGE_SEC_*`, `RANGE_PRIV_*`, `RGL_*`, and per-channel HBM E2E counter wrap/count registers.
- Dependencies: no local code dependencies beyond C preprocessing; operational dependency is on external hardware-access code and semantics defined elsewhere.
- Integration role: maps the same functional register layout onto the `0x3D6xxx` region for instance 5. The repeated naming makes this usable in per-port/per-router initialization code with instance-specific include selection.
- Risks/study notes: the header mixes configuration registers and live counter/status registers in one flat namespace, so callers must know which are write-once, reset, or read-only. The `*_CTR_SET_EN`, `*_CTR_WRAP`, and `*_CTR_CNT` triplets are a good study anchor for the counter programming pattern.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_6_regs.h`
- Purpose: auto-generated absolute register map for `NIF_RTR_CTRL_6`.
- Important symbols/configuration: `mmNIF_RTR_CTRL_6_*` constants cover the full same schema as prior files, rooted at `0x3E6108`: permission selection, HBM/SRAM polynomial registers, scrambling and rate limiting, E2E controls and counters, non-linear SRAM/HBM bank and offset maps, secure/private range tables for AW and AR, hit registers, and RGL tuning/watchdog.
- Dependencies: external consumers must supply register access methods and any bitfield metadata; this file contributes only the numeric address layer.
- Integration role: final visible RTR controller instance in this subset; it preserves the same offsets as `_0` through `_5`, showing a repeated block design with a `0x100000` base stride between adjacent instances.
- Risks/study notes: these headers are low-level ABI material, so generated-address drift would break hardware programming even if C code still compiles. Best way to study is to learn one instance’s symbol families thoroughly, then treat the other six files as address-base variants of the same register block.
