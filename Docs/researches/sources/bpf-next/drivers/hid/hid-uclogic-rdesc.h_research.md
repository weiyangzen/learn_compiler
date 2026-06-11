# Research: sources/bpf-next/drivers/hid/hid-uclogic-rdesc.h

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-uclogic-rdesc.h`
Purpose: public declarations for the UC-Logic descriptor catalog and template constants.

Important symbols/configuration: original descriptor size constants used for guarded replacement; placeholder macros and enum `uclogic_rdesc_ph_id`; virtual report IDs for pen/frame/touch/dial/battery; extern declarations for all fixed/template descriptor arrays and the probe payload; constants like `UCLOGIC_RDESC_UGEE_G5_FRAME_RE_LSB` expose byte/bit offsets later consumed by runtime rewriting.

Dependencies/integration: consumed by `hid-uclogic-params.c`, tests, and indirectly by `hid-uclogic-core.c` through populated params.

Risks: acts as a cross-file protocol contract, so stale sizes/IDs would break both probing and raw-event transforms. Study notes: this header is the quickest map of supported descriptor families and placeholder semantics.
