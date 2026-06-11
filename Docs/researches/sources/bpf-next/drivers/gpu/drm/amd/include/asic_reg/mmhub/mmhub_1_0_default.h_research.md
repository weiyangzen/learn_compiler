# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_default.h

Source group: `group-001487-47fae033f461`
Grouped report: `Docs/researches/groups/group-001487-47fae033f461_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_default.h`
Purpose: reset/default-value table for MMHUB 1.0 register blocks. This is not executable logic; it captures the expected power-on or default programmed state for many MMHUB subsystems.

Important symbols/configuration: the file is organized by address block comments. `mmhub_dagbdec` covers DAGB read/write client routing, burst/lazy timers, VC control, credits, FIFOs, and perf counters for `DAGB0` and `DAGB1`. `mmhub_ea_mmeadec` covers DRAM/IO client-to-group mapping, urgency/aging/queuing policy, address decode/bank/hash configuration, SDP arbitration, EDC/DSM, and clock gating for `MMEA0` and `MMEA1`. Later sections define defaults for power control (`PCTL*`), VM L1/L2 TLB and ATC caches (`mmATC_L2_*`, `mmVM_L2_*`), VM contexts 0-15, invalidate engines 0-17, page table base/start/end registers, virtualization/shared-hub registers, and MMIO/system aperture placement.

Dependencies: consumed by MMHUB init, validation, bring-up, or golden-register checking code elsewhere. It pairs conceptually with separate offset and mask headers that define where these registers live and how their fields are interpreted.

Integration role: provides the baseline configuration contract for MMHUB hardware blocks. Driver code can use these constants to seed hardware, verify expected defaults after reset, or encode per-ASIC “golden settings” logic.

Risks: these are raw constants with no semantic explanation in-file, so misuse is easy if code assumes they are universally safe to write back unchanged. The data is extremely ASIC- and block-specific; transplanting defaults across MMHUB revisions would be unsafe. Large repeated tables for contexts, invalidate engines, and mirrored instances (`0`/`1`) also make omission or wrong-index bugs likely in any consuming loop code.

Study notes: start from the address block boundaries; each block corresponds to a distinct hardware unit. For understanding VM bring-up, the most relevant clusters are `mmVM_L2_*`, `mmVM_CONTEXT*_*`, and `mmVM_INVALIDATE_ENG*_*`. For fabric/arbitration behavior, focus on `DAGB*` and `MMEA*` defaults, especially burst, credit, urgency, and mapping tables.
