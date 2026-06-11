# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-340.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-340.c`
Purpose: Hardware-ops implementation for Qualcomm CSID revision 340.

Important symbols/configuration: Defines register offsets for reset, IRQ, CSI2 RX config, and per-RDI configuration; `__csid_configure_rx()` programs active lanes, lane mapping, and PHY index; `__csid_configure_rdi_stream()` derives internal CID fields from VC/DT and programs RDI as NOP decode for raw dump; `csid_reset()` waits on `reset_complete` after asserting reset strobes; `csid_ops_340` publishes the revision-specific callbacks.

Dependencies/integration: Plugs into generic `camss-csid.c` through `struct csid_hw_ops`; uses `csid_get_fmt_entry()` and common `csid_device` state.

Risks: `CSID_RDI_CFG0_VC_MASK` is only `GENMASK(23, 22)` here while comments describe a wider VC field; the visible code assumes 4 VCs anyway. No test generator support.

Study notes: This is a compact gen2-style implementation with multi-VC support through multiple RDI ports, but without the heavier wrapper/buf-done handling seen in newer revisions.
