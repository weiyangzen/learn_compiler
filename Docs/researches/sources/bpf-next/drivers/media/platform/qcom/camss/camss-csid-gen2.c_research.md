# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen2.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen2.c`
Purpose: Shared CSID generation-2 hardware-ops implementation, including lite/non-lite offset handling and test generator support.

Important symbols/configuration: Extensive register macros abstract gen2 lite/full layouts; `__csid_configure_testgen()` programs VC, blanking, LFSR seed, frame size, data type, payload mode, and lane count; `__csid_configure_rdi_stream()` sets timestamping, decode mode `DECODE_FORMAT_PAYLOAD_ONLY`, VC/DT/DT_ID, drop/crop defaults, and enable bit; `csid_reset()` clears/arms reset-done IRQ and preserves registers by strobing reset bits; `csid_ops_gen2` exports the callbacks.

Dependencies/integration: Uses `csid_is_lite()`, generic `csid_device` format/phy/testgen state, and common testgen mode list. Serves as the baseline for other gen2-derived revisions.

Risks: The code configures only enabled VCs, so stale state on disabled channels relies on reset/previous programming. Testgen and external PHY use the same per-VC RDI path, so control-plane mistakes can affect all enabled streams.

Study notes: This file is the reference for gen2 semantics; compare 340/680 to see which pieces were specialized later.
