# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/common-spectral.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/common-spectral.c`
Implements spectral-scan FFT parsing, validation, relayfs/debugfs export, and runtime control of spectral scan modes. Key pieces are `ath_cmn_process_fft`, HT20/HT20-40 sample handlers/validators, `ath9k_cmn_spectral_scan_trigger`, `ath9k_cmn_spectral_scan_config`, and debugfs controls for mode/count/period/FFT period; it also feeds entropy via `add_device_randomness`. It depends on hardware spectral ops, relayfs, RX PHY-error frames, `ath_spec_scan_priv`, and channel width/type from cfg80211; integration-wise it converts raw PHY error payloads into TLV FFT samples for userspace analysis. Risks are parser fragility around malformed/truncated sample layouts, several hardware-specific correction heuristics for missing/extra bytes, and output-buffer backpressure causing silent sample drops.
