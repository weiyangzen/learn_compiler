# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v12_0.c

Source group: `group-001361-7c813125bbe8`
Grouped report: `Docs/researches/groups/group-001361-7c813125bbe8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/umc_v12_0.c`
Purpose: UMC v12.0 RAS/ECC implementation for newer AMD memory controllers. It handles error counting, status classification, MCA-to-physical-address conversion, deferred error logging, bad-page retirement support, and ACA integration.

Important symbols/configuration: `get_umc_v12_0_reg_offset()` computes node/UMC/channel register addressing with cross-node offset support. Error classifiers are `umc_v12_0_is_deferred_error`, `umc_v12_0_is_uncorrectable_error`, and `umc_v12_0_is_correctable_error`. Address conversion centers on `umc_v12_0_convert_error_address()`, `umc_v12_0_get_retire_flip_bits()`, and `adev->umc.flip_bits`. `umc_v12_0_ras` wires the version into generic `amdgpu_umc_ras` callbacks. ACA path is implemented by `umc_v12_0_aca_bank_parser()` and `umc_v12_0_aca_info`.

Dependencies/integration: depends heavily on `amdgpu_ras`, `amdgpu_umc`, PSP RAS address translation (`psp_ras_query_address`), SMUIO socket/die helpers, generic channel iteration (`amdgpu_umc_loop_channels`), and ACA bank decoding/logging. It also consumes generated register offset and bitfield headers.

Integration role: this is the version-specific backend used by generic amdgpu RAS plumbing. It translates raw MCA/UMC state into counted CE/UE/DE events, retired page records, and persistent deferred-error bookkeeping.

Risks: the address-retirement logic is highly hardware-specific and branches on `num_umc`, NPS mode, HBM vs HBM3E, and IP version. Small mistakes in flip-bit tables, row-bit reconstruction, or die/socket decoding would corrupt bad-page retirement. The code also mixes live register reads with cached ACA/ECC logs, so ordering and clearing semantics matter.

Study notes: follow the control flow in three layers: classification (`*_is_*error`), channel iteration/query (`query_*count/address`), then deferred-error persistence (`update_ecc_status`, radix tree log, page retirement). The flip-bit setup is the key to understanding why one normalized MCA address may expand into multiple candidate physical pages.
