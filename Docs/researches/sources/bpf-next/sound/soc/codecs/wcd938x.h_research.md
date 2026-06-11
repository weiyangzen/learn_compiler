# Research: sources/bpf-next/sound/soc/codecs/wcd938x.h

Source group: `group-004330-3a1ef95af8fb`
Grouped report: `Docs/researches/groups/group-004330-3a1ef95af8fb_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd938x.h`
- **Purpose:** Hardware ABI header for WCD938x. It defines the codec CSR/register map, bit masks, SoundWire port/channel numbering, shared private data structures, and conditional prototypes for the SoundWire transport helpers.
- **Important symbols/configuration:**  
  - Register namespace spans analog (`0x3000`), newer analog/int blocks (`0x3100`), and digital (`0x3400`) regions, with `WCD938X_MAX_REGISTER` marking regmap bounds.  
  - Bitfield macros used throughout the C driver are centralized here: clock enables, micbias control (`WCD938X_MICB_*`), PA/ref enables, MBHC thresholds/modes, PDM watchdog bits, TX/RX clock masks, etc.  
  - SoundWire topology is encoded by `enum wcd938x_{tx,rx}_sdw_ports` and `enum wcd938x_{tx,rx}_sdw_channels`; these are the channel ids used by ALSA controls and port-configuration code.  
  - `struct wcd938x_sdw_priv` is the transport-side state shared with codec code: slave handle, stream config/runtime, per-port config array, channel mapping table, port enable bitmap, active port count, direction flag, shared `slave_irq`, and TX regmap.
- **Dependencies:** Linux SoundWire headers, `regmap`, and the `struct wcd_sdw_ch_info` type from external common code. The `CONFIG_SND_SOC_WCD938X_SDW` guard determines whether real helper APIs are available.
- **Integration role:** This header is the contract between the aggregate codec driver and the SoundWire slave implementation. The aggregate codec uses the enums/macros directly and calls `wcd938x_sdw_{hw_params,free,set_sdw_stream}` through the prototypes/stubs defined here.
- **Risks / tricky areas:**  
  - The file is pure definitions, so correctness depends on register and bit-mask fidelity; any mismatch becomes silent hardware misprogramming.  
  - Stub helpers return `-EOPNOTSUPP` when `CONFIG_SND_SOC_WCD938X_SDW` is off, so callers must tolerate transport unavailability.  
  - Several macros encode semantic values, not just masks (`WCD938X_MICB_ENABLE`, `WCD938X_REGULATOR_MODE_CLASS_AB`, etc.); mixing them up with bit positions would be easy during maintenance.
- **Study notes:** Read this header beside `wcd938x.c`; most “magic” register writes in the driver resolve cleanly once the mask/value macros and SoundWire channel enums are visible.
