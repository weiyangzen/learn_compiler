# Research: sources/bpf-next/drivers/gpu/drm/radeon/ci_smc.c

Source group: `group-001774-3f22a5218c63`
Grouped report: `Docs/researches/groups/group-001774-3f22a5218c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/ci_smc.c`
- Purpose: low-level CI SMC support layer. It provides SRAM read/write/copy primitives, firmware upload, and basic SMC reset/clock/start state control.
- Important symbols/configuration:
  - Address validation/setup: `ci_set_smc_sram_address()`.
  - Bulk SRAM writer: `ci_copy_bytes_to_smc()`, including BE packing and tail-byte read-modify-write.
  - Lifecycle controls: `ci_start_smc()`, `ci_reset_smc()`, `ci_stop_smc_clock()`, `ci_start_smc_clock()`, `ci_is_smc_running()`.
  - Boot helper: `ci_program_jump_on_start()` writes a 4-byte jump instruction at SMC address `0x0`.
  - Firmware upload: `ci_load_smc_ucode()`, supporting both “new_fw” headered blobs and legacy family-specific offsets/sizes.
  - Scalar SRAM accessors: `ci_read_smc_sram_dword()`, `ci_write_smc_sram_dword()`.
- Dependencies:
  - Uses Radeon register macros and firmware metadata from `radeon_ucode.h`, `ppsmc.h`, `cikd.h`, and `ci_dpm.h`.
  - Synchronizes indirect SMC SRAM access with `rdev->smc_idx_lock`.
- Integration role:
  - This file is the mechanism layer beneath `ci_dpm.c`: all SMC table uploads, firmware header reads, and soft-register writes flow through these helpers.
  - It encapsulates the indirect indexed SRAM path and the endian/locking rules required for safe SMC memory access.
- Risks / sharp edges visible in code:
  - Strict alignment/range checks reject non-4-byte-aligned SRAM accesses; callers must handle packed structures carefully.
  - `ci_program_jump_on_start()` passes `sizeof(data)+1` as the SRAM limit for address `0x0`; it works for the 4-byte write but is unusually narrow and worth verifying if reused as a pattern.
  - Firmware upload assumes size is 4-byte aligned and writes directly with auto-increment; malformed firmware metadata would be fatal.
  - `ci_is_smc_running()` uses a heuristic (`!CK_DISABLE && pc_c >= 0x20100`) rather than an explicit state bit.
- Study notes:
  - This file is small but foundational: understand its locking and BE SRAM layout before reading the table-construction code in `ci_dpm.c`.
  - The distinction between MMIO register space and indirect SMC SRAM space is central; these helpers only cover the latter plus a few SMC control registers.
