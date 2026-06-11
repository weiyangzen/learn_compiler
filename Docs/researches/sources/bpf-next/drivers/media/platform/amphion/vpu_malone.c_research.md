# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_malone.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_malone.c`
- Purpose: decoder-specific RPC backend for the Malone firmware: shared-memory layout, stream-buffer programming, format gating/remapping, decode-parameter marshaling, command/message translation, decode-event unpacking, and coded-stream/start-code munging.
- Important symbols/config: `malone_iface` and `vpu_dec_ctrl` define shared memory; `fmt_mappings[]` maps V4L2 codecs to Malone enums; `vpu_malone_set_decode_params()`, `vpu_malone_pack_cmd()`, `vpu_malone_unpack_msg_data()`, `vpu_malone_input_frame()` are the core interface; module param `low_latency` changes per-frame padding behavior.
- Dependencies/integration: plugged into decoder side of `vpu_rpc.c`; depends on i.MX8Q system-config helpers, stream-buffer helpers, color converters, and session timestamp commands.
- Risks/study notes: many codec-specific hacks live here (VC1/VP8/SPK synthetic headers, EOS/abort padding, HEVC display-delay firmware-version gate); frame-mode vs non-frame-mode input materially changes bitstream framing; format enablement for RV codecs is toggled dynamically from firmware version bits.
