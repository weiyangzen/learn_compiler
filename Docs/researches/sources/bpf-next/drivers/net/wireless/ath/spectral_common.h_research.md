# Research: sources/bpf-next/drivers/net/wireless/ath/spectral_common.h

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/spectral_common.h`
- Purpose: Shared ABI definitions for spectral/FFT sample export to userspace.
- Important symbols: bin-count constants, `enum ath_fft_sample_type`, `struct fft_sample_tlv`, `fft_sample_ht20`, `fft_sample_ht20_40`, `fft_sample_ath10k`, `fft_sample_ath11k`.
- Dependencies/config: Pure packed-structure header with big-endian fields.
- Integration role: Binary format contract for debugfs or other sample-export paths across ATH drivers.
- Risks: Structure packing and endian annotations are ABI-critical. `data[]` flexible arrays require callers to size buffers from the leading TLV length.
- Study notes: Comments explicitly say type/length must stay at the front for compatibility.
