# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen3.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen3.c`
Purpose: CSID hardware-ops for generation 3 Qualcomm blocks, including 690-specific lite/full offsets, wrapper routing, RUP/AUP command handling, and CSID-originated buf-done notifications.

Important symbols/configuration: `__csid_configure_wrapper()` enables internal CSID to IFE unless the block is lite; `__csid_configure_rdi_stream()` programs timestamping, payload-only decode, DT/VC mapping, MIPI packing, and IRQ subsample defaults; `csid_subdev_reg_update()` manipulates `CSID_RUP_AUP_CMD`; `csid_isr()` clears top/RX/RDIN/buf-done interrupts, clears reg-update on `RUP_DONE_IRQ_STATUS`, and signals `camss_buf_done()`; `csid_reset()` masks top and per-RDI buf-done interrupts before reset.

Dependencies/integration: Depends on `camss->res->version` for 690-specific offset logic and on generic CSID VC state. Test generator hook exists but is effectively disabled (`return 0`, `nmodes = DISABLED`).

Risks: Offset macros are conditional on both lite/full and SoC version, making address correctness resource-sensitive. `__csid_configure_rdi_stream()` only sets enable, never clears it on disable in the visible code path except by rewriting base config before conditional OR, so disable semantics depend on rewritten zeroed config.

Study notes: Gen3 shifts more synchronization responsibility into CSID itself, especially for RUP and buf-done signaling toward downstream blocks.
