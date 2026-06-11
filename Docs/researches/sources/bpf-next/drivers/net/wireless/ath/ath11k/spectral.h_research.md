# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/spectral.h

Source group: `group-002736-8d8a120c7456`
Grouped report: `Docs/researches/groups/group-002736-8d8a120c7456_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/spectral.h`
Purpose: public interface and per-radio state container for the spectral subsystem.

- Important symbols/config:
  - `enum ath11k_spectral_mode` defines disabled, background, and manual operation.
  - `struct ath11k_spectral` stores the direct buffer ring, relay/debugfs handles, mode/count/FFT size, and state flags `enabled`/`is_primary`.
  - `#ifdef CONFIG_ATH11K_SPECTRAL` exposes real APIs or inline no-op stubs.
- Dependencies:
  - Includes shared spectral sample definitions from `../spectral_common.h` and ring machinery from `dbring.h`.
  - Depends on kernel relayfs/debugfs types via members, though those headers are not included here directly.
- Integration role:
  - Embedded in `struct ath11k` and used by init/deinit, VIF stop, and data-path code in `spectral.c`.
  - Build-time feature gate keeps callers simple by always providing symbols.
- Risks:
  - `enabled` is documented as protected by `lock`, but `mode`, `count`, and `fft_size` are also mutated across paths; callers must honor the locking discipline established in `spectral.c`.
  - Stubbed-out behavior under disabled config returns success/NULL, so callers must tolerate feature absence.
- Study notes:
  - This header is small; most semantics live in `spectral.c`.
  - The key thing to remember is the split between config mutex for control paths and spinlock for active spectral state.
