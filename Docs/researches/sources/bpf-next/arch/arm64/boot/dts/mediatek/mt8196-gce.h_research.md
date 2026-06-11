# Research: sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8196-gce.h

Source group: `group-000724-8aceed174550`
Grouped report: `Docs/researches/groups/group-000724-8aceed174550_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/mediatek/mt8196-gce.h`
- Purpose: Event/token definition header for MT8196 GCE/CMDQ usage. It gives numeric IDs for thread priorities, hardware events on two GCE cores, and software synchronization tokens.
- Important symbols/configuration: `CMDQ_THR_PRIO_*` defines priorities 0-7. GCE0 event space is display-oriented (`DISP*`, `MML*`, `OVL*`, `DSI/DP/DPTX`, power events). GCE1 event space is non-display oriented (`VENC*`, `VDEC*`, `IMG*`, `CAM*`, `SMI*`). Many ranges are parameterized with macros like `CMDQ_EVENT_DISP0_STREAM_SOF(n)` and `CMDQ_SYNC_TOKEN_IMGSYS_POOL(n)`. Software-token blocks define display sync, GPR timer/resource locks, ISP/image power handshakes, secure-world completion, and user tokens.
- Dependencies: No includes; this is a pure numeric binding header. Its consumers are expected to be CMDQ/GCE-aware drivers and DTS/include users that need stable event IDs.
- Integration role: Acts as the symbolic contract between client drivers and the CMDQ/GCE firmware/hardware programming model. Drivers can wait on, clear, or signal these IDs without hardcoding raw integers.
- Risks: Numeric stability matters: changing values breaks driver behavior even if code still compiles. Visible aliasing exists in the common software token block: `CMDQ_SYNC_TOKEN_USER_1` and `CMDQ_SYNC_TOKEN_TPR_LOCK` are both `942`, and `CMDQ_SYNC_TOKEN_POLL_MONITOR` and `CMDQ_SYNC_TOKEN_TZMP_DISP_WAIT` are both `943`; that may be intentional sharing, but it is a sharp edge for consumers assuming uniqueness. Parameterized macros also rely on callers staying within the commented ranges; there is no bounds enforcement.
- Study notes: The comments are unusually informative and explain scheduling and token semantics, not just names. For analysis, split the file into three layers: priority model, GCE0/GCE1 hardware event maps, and software-token namespaces. The parameterized range macros are the key abstraction because they compress large contiguous event families into arithmetic definitions.
