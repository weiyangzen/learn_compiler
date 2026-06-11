# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/spectral.c

Source group: `group-002736-8d8a120c7456`
Grouped report: `Docs/researches/groups/group-002736-8d8a120c7456_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/spectral.c`
Purpose: runtime support for ath11k spectral scanning, including WMI configuration/triggering, direct-buffer ring setup, TLV parsing, FFT sample extraction, and debugfs/relay exposure.

- Important symbols/config:
  - Constants bound sample sizes and parsing expectations: `ATH11K_SPECTRAL_*`, TLV tags/signature, min/max bins, timeout, relay buffer sizing.
  - `create_buf_file_handler`/`remove_buf_file_handler` bridge relayfs to debugfs.
  - `ath11k_spectral_scan_config()` programs WMI spectral parameters and tracks mode/count/FFT size.
  - `ath11k_spectral_scan_trigger()` issues clear+trigger WMI enable commands.
  - Debugfs handlers expose `spectral_scan_ctl`, `spectral_count`, and `spectral_bins`.
  - `ath11k_spectral_pull_summary()` and `_pull_search()` decode firmware TLVs into driver-local reports.
  - `ath11k_spectral_process_data()` is the core direct-buffer callback; it validates TLVs, handles the summary/search pairing, and emits `fft_sample_ath11k` samples through relayfs.
  - `ath11k_spectral_process_fft()` computes bin counts from hardware parameters, handles 160 MHz fragmentation, fills sample metadata, and parses FFT bins.
- Dependencies:
  - Uses relayfs/debugfs, WMI control path, direct buffer ring helpers (`ath11k_dbring_*`), and hardware capability fields under `ab->hw_params.spectral`.
  - Depends on `struct ath11k`, `struct ath11k_vif`, and DMA metadata from firmware.
- Integration role:
  - Sits between firmware spectral DMA events and userspace tools reading relayfs/debugfs.
  - Hooks into per-radio init/deinit and VIF lifecycle (`ath11k_spectral_vif_stop()`).
  - Uses `conf_mutex` for configuration state and `spectral.lock` for fast-path sample parsing/state.
- Risks:
  - Format handling is hardware-parameter driven; wrong `fft_sz`, `fft_hdr_len`, or padding values will mis-parse the stream.
  - `ath11k_spectral_process_data()` assumes summary arrives before search FFT; malformed or reordered buffers could produce stale `summ_rpt`.
  - 160 MHz fragmentation toggles `is_primary`; missing or dropped paired reports could desynchronize primary/secondary frequency assignment.
  - Several paths reject invalid bin counts and bad signatures, so firmware quirks can cause silent drops beyond warnings.
- Study notes:
  - Start from `ath11k_spectral_init()` and `ath11k_spectral_ring_alloc()` to see setup, then trace `ath11k_spectral_process_data()` for the data path.
  - The debugfs control path is simple but important: mode changes reprogram WMI state before manual triggers.
  - The code includes an explicit workaround for a summary TLV length hardware bug.
