# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux.c

Source group: `group-001657-9e116dc22533`
Grouped report: `Docs/researches/groups/group-001657-9e116dc22533_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux.c`

This file implements the low-level Intel DP AUX transport for i915: register selection by platform, clock-divider/send-control programming, power/VDD handling, packet packing, retries, and the `drm_dp_aux.transfer` callback.

- Purpose and flow:
  `intel_dp_aux_init()` selects platform-specific register accessors and AUX timing callbacks, initializes `drm_dp_aux`, allocates a human-readable AUX name, installs the transfer hook, and enables DPCD probing. `intel_dp_aux_transfer()` converts a DRM AUX message into raw header/data buffers, calls `intel_dp_aux_xfer()`, and maps hardware replies back into DRM AUX semantics.
- Important symbols and configuration:
  Message marshalling uses `intel_dp_aux_header()`, `intel_dp_aux_pack()`, and `intel_dp_aux_unpack()`. Hardware transactions go through `intel_dp_aux_xfer()`, which manages port locking, display power, PPS/VDD, PM QoS latency, busy detection, up to multiple clock-divider variants, and per-attempt retry logic. Platform specialization is split across register selectors (`g4x_*`, `ilk_*`, `skl_*`, `tgl_*`, `xelpdp_*`) and timing helpers (`*_get_aux_clock_divider()`, `*_get_aux_send_ctl()`, `intel_dp_aux_fw_sync_len()`).
- Dependencies and integration role:
  This code bridges DRM’s generic AUX framework to Intel hardware. It depends on display power domains, PPS/VDD control, Type-C/TBT mode state, uncore register access, AUX register macros, and platform feature detection. All higher-level DPCD, EDID, HDCP, and tunnel transactions in `intel_dp.c` ultimately rely on this transport.
- Risks and tricky areas:
  AUX is timing-sensitive and stateful. The implementation guards against disconnected external ports, stale busy bits, receive/timeout errors, and the hardware’s 20-byte message limit. It also has careful locking and power sequencing around eDP VDD and shared PPS state. Regressions here can surface as generic DPCD/EDID flakiness, so the platform-specific divider/send-control selection and the retry/error mapping are high-value review areas.
- Study notes:
  The key path is `intel_dp_aux_transfer()` -> `intel_dp_aux_xfer()`. Read that with the register accessor setup in `intel_dp_aux_init()`. The distinction between DRM AUX request types and raw Intel AUX transactions is cleanly localized here, which makes this file a good boundary for debugging link-management failures below DPCD helper level.
