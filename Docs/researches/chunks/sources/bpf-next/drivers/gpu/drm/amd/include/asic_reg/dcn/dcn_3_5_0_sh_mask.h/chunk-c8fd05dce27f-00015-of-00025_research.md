## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

Partial view of an auto-generated bitfield-definition header for AMD DCN 3.5 display hardware. This chunk is almost entirely `#define` pairs of `__SHIFT` and `__MASK` constants, used to pack/unpack MMIO register fields without hardcoding bit positions in driver logic. The chunk begins mid-macro, so it is not a self-contained compilation unit by itself.

**Purpose**
- Encodes hardware register field layouts for display pipeline blocks, especially DisplayPort/HDMI transmit and metadata/audio packet paths.
- Provides per-register-field constants rather than executable logic; correctness here is structural, not algorithmic.
- ABI/tooling relevance is high: these values must exactly match ASIC register layouts.

**Important symbols and visible block families**
- `DP2_*` and `DP3_*`: DisplayPort transmitter/control fields for two pipe instances.
  - Video timing/MSA: `DP*_DP_MSA_TIMING_PARAM{1..4}`, `DP*_DP_MSA_MISC`, `DP*_DP_MSA_VBID_MISC`
  - Link/video control: `DP*_DP_LINK_CNTL`, `DP*_DP_VID_STREAM_CNTL`, `DP*_DP_LINK_FRAMING_CNTL`, `DP*_DP_VID_TIMING`
  - PHY/training/test: `DP*_DP_DPHY_*`, `DP*_DP_HBR2_EYE_PATTERN`, `DP*_DP_DPHY_FAST_TRAINING*`, `DP*_DP_DPHY_PRBS_CNTL`
  - Secondary data packets / metadata / audio: `DP*_DP_SEC_*`, `DP*_DP_GSP{8..11}_CNTL`, `DP*_DP_SEC_METADATA_TRANSMISSION`, `DP*_DP_SEC_AUD_{N,M}*`
  - ALPM/power features: `DP*_DP_ALPM_CNTL`, `DP*_DP_AUXLESS_ALPM_CNTL{1..5}`
  - MST/MSO/MSE-related scheduling: `DP*_DP_MSO_CNTL*`, `DP3_DP_MSE_*`
- `VPG3_*` and `VPG4_*`: Video Packet Generator register fields for generic packets, GSP frame/immediate updates, ISRC, MPEG info, and memory power state.
- `AFMT3_*` and `AFMT4_*`: Audio formatter fields for HDMI/DP audio layout, infoframes, IEC 60958 channel status, CRC, ramp/test, and memory power.
- `DIG3_*`: Digital frontend/backend, HDMI, TMDS, FIFO, test pattern, CRC, generic HDMI packet scheduling, and double-buffer control.
- `DME3_*`: Metadata engine control and memory power.
- Naming convention is consistent: `<BLOCK>_<REGISTER>__<FIELD>__SHIFT` plus matching `__MASK`.

**Dependencies and integration role**
- The header itself depends only on the C preprocessor.
- It implicitly depends on external code to apply these constants when reading/writing registers; this chunk provides no helpers or register addresses.
- The duplicated instance prefixes (`DP2`, `DP3`, `VPG3`, `VPG4`, `AFMT3`, `AFMT4`, `DIG3`) show that the same logical hardware block is instantiated per pipeline/link.
- Consumers must pair the right instance prefix with the right hardware block; the header does not enforce that.

**Risks**
- Very high copy/paste / instance-selection risk: `DP2_*` and `DP3_*` sections are nearly identical, so using the wrong instance’s macro can silently program the wrong field layout namespace.
- No type safety: masks and shifts are raw integer literals with `L` suffixes.
- Maintenance risk from generated bulk headers: small generation errors propagate widely and are hard to review manually.
- Chunk starts mid-definition and ends mid-`AFMT4_AFMT_AUDIO_PACKE...`; this partial view should not be treated as complete coverage of the file.
- Some fields are stateful or handshake-related (`*_PENDING`, `*_TAKEN_CLR`, `*_ACK`, `*_MISSED`, `*_LOCK`); misuse in driver code can create timing-sensitive hardware bugs even though the constants themselves are simple.

**Study notes**
- Read these macros as register schema, not logic.
- Focus on recurring control patterns:
  - enable/disable bits
  - double-buffer / pending / taken / ack handshakes
  - line/frame scheduling for metadata and generic packets
  - PHY training/test/CRC instrumentation
  - audio packet and IEC 60958 formatting
- For reverse-engineering or tracing driver behavior, group by register family rather than reading linearly; the chunk is organized by hardware block instance.
