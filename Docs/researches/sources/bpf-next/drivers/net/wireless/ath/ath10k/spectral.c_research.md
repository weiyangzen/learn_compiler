# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/spectral.c

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/spectral.c`
- Purpose: spectral scan support, including FFT sample decoding from PHY error reports, debugfs control plane, and relayfs streaming of spectral samples to userspace.
- Important symbols: `ath10k_spectral_process_fft()`, `ath10k_spectral_scan_{config,trigger}()`, `ath10k_get_spectral_vdev()`, debugfs handlers for `spectral_scan_ctl`, `spectral_count`, `spectral_bins`, and relay callbacks `rfs_spec_scan_cb`.
- Configuration: spectral mode can be disabled/background/manual; FFT bin count is derived from `fft_size` and `WMI_SPECTRAL_BIN_SCALE_DEFAULT`. Bin length may be corrected by `ath10k_spectral_fix_bin_size()` using `hw_params.spectral_bin_discard`.
- Dependencies: ath10k core/debug/WMI ops, relayfs, debugfs, PHY error/FFT report definitions from visible includes, and per-vif state under `conf_mutex`.
- Integration role: converts firmware PHY FFT reports into `fft_sample_ath10k` TLVs for userspace tooling and exposes runtime spectral controls via debugfs.
- Risks/study notes: FFT decoding is heuristic in places. 80 MHz with 64 bins is explicitly rejected; “22/44/88 MHz” remapping is a documented empirical workaround, not a clean hardware spec mapping. Correct vif selection and mode reconfiguration depend on `conf_mutex`.
