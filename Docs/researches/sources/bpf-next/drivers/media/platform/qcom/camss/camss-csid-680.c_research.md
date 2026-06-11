# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-680.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-680.c`
Purpose: CSID hardware-ops for newer Qualcomm revision 680 with wrapper IO-path configuration, buf-done interrupts, RUP/reg-update tracking, and per-RDI multi-VC operation.

Important symbols/configuration: `__csid_configure_top()` enables internal CSID to IFE routing in wrapper registers; `__csid_configure_rdi_stream()` programs per-VC RDI config, timestamps, drop/crop enables, MIPI packing, and IRQ subsampling defaults; `csid_reg_update()`/`csid_reg_update_clear()` manipulate `CSID_REG_UPDATE_CMD`; `csid_isr()` clears top/RX/RDIN/buf-done interrupts, completes reset, clears RUP state, and calls `camss_buf_done()`; `csid_ops_680` exposes `reg_update`.

Dependencies/integration: Depends on wrapper base in `camss`, parent buffer-done handling through `camss_buf_done()`, and generic CSID VC bookkeeping. This revision moves more bus-done/RUP signaling into CSID.

Risks: RDI setup enables many knobs (`DROP_*`, `CROP_*`) by default without programming explicit patterns beyond zero/one defaults; correctness depends on hardware semantics of those defaults. The file mixes lite/full offsets and wrapper routing, so resource descriptions must match hardware exactly.

Study notes: This is the best visible example of CSID acting as a multi-stream demux feeding downstream write masters, not just simple CSI decoding.
