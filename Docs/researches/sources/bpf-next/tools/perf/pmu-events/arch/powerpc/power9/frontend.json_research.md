# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/frontend.json

Source group: `group-004454-fee76406adb2`
Grouped report: `Docs/researches/groups/group-004454-fee76406adb2_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/frontend.json`
Purpose: a large Power9 event table centered on frontend/dispatch/completion behavior, but also containing data-source, translation, threshold, branch, and marked-latency events. It mixes user-visible stall diagnostics with instruction-fetch and translation locality counters.

Important symbols: instruction-side translation events (`PM_IPTEG_FROM_*`), issue/dispatch/ICT-adjacent events (`PM_NTC_ISSUE_HELD_DARQ_FULL`, `PM_LSU_SRQ_FULL_CYC`, `PM_LSU_REJECT_LMQ_FULL`), completion-stall reasons (`PM_CMPLU_STALL_*`), load-source events (`PM_DATA_FROM_L3_*`, `PM_DPTEG_FROM_*`), and threshold counters (`PM_THRESH_*`). Dependencies are strong with `metrics.json`, which references many of these exact names for CPI breakdowns.

Integration role: supplies much of the raw event vocabulary needed to explain frontend starvation versus backend completion delay. It also bridges into memory-locality analysis through reload-source counters and into marked sampling through `PM_MRK_*` events.

Risks: very high semantic density; multiple families differ only by suffix (`_NO_CONFLICT`, `_MEPF`, `_DISP_CONFLICT`, `_ECO_*`), so symbol mix-ups are easy. `PM_SUSPENDED` with `EventCode: "0x0"` is a special sentinel-style entry and should not be treated like a normal PMU source counter.

Study notes: split the file mentally into four clusters: instruction-side translation, completion stalls, reload-source attribution, and marked/threshold support. That makes the naming patterns much easier to retain.
