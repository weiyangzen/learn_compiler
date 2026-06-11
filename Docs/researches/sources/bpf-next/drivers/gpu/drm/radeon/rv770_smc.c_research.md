# Research: sources/bpf-next/drivers/gpu/drm/radeon/rv770_smc.c

Source group: `group-001795-1e902dcba635`
Grouped report: `Docs/researches/groups/group-001795-1e902dcba635_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770_smc.c`
Implements low-level SMC SRAM access, interrupt-vector programming, SMC start/stop/reset/clock control, host-to-SMC messaging, and microcode loading for multiple Radeon families.

Important symbols/configuration:
- Per-family interrupt vector tables (`rv770_smc_int_vectors`, `rv730_smc_int_vectors`, … `cayman_smc_int_vectors`) are static byte arrays written into SMC interrupt vector registers.
- `rv770_set_smc_sram_address()` enforces 4-byte alignment and a caller-supplied SRAM limit before programming `SMC_SRAM_ADDR`.
- `rv770_copy_bytes_to_smc()` writes firmware/state bytes into SMC SRAM under `rdev->smc_idx_lock`; it converts host bytes into big-endian SMC dwords and does read-modify-write for tail bytes.
- `rv770_program_interrupt_vectors()` skips any vector bytes before `FIRST_SMC_INT_VECT_REG` and writes aligned dwords into `SMC_ISR_FFD8_FFDB + i`.
- `rv770_send_msg_to_smc()` polls `SMC_MSG` for a response using `rdev->usec_timeout`; `rv770_wait_for_smc_inactive()` polls `SMC_STOP_MODE`.
- `rv770_load_smc_ucode()` selects family-specific ucode/vector start addresses and sizes, clears SRAM, copies `rdev->smc_fw->data`, and programs interrupt vectors.

Dependencies and integration role:
- Includes Linux firmware support plus Radeon core headers, register definitions (`rv770d.h`), SMC layout/API (`rv770_smc.h`), AtomBIOS support, and `radeon_ucode.h` for family-specific firmware placement constants.
- Relies on register access macros (`RREG32`, `WREG32`, `WREG32_P`), `spin_lock_irqsave`, `udelay`, `DRM_ERROR`, and the `radeon_device` fields `smc_fw`, `family`, `smc_idx_lock`, and `usec_timeout`.
- This is the loader/control layer beneath higher-level DPM code declared in `rv770_dpm.h`.

Risks and study notes:
- Byte order matters: SRAM writes and vector programming explicitly treat SMC memory as big-endian.
- `rv770_wait_for_smc_inactive()` always returns `PPSMC_Result_OK` if the SMC is running, even if the poll loop times out; callers do not get a timeout/failure signal here.
- `rv770_load_smc_ucode()` calls `BUG()` on an unknown ASIC after logging; that is a hard failure path.
- Boundary checking is strict but caller-driven via `limit`; understanding the source of each limit is important when tracing SRAM layout safety.
