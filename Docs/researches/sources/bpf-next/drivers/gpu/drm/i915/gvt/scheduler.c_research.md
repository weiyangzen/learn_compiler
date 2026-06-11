# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/scheduler.c

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/scheduler.c`
- Purpose: core GVT workload scheduler for vGPU submissions. It builds shadow contexts/ring buffers, dispatches guest work as `i915_request`s, tracks schedule-in/out events, and copies completion state back into guest memory.
- Important symbols: `populate_shadow_context()`, `intel_gvt_scan_and_shadow_workload()`, `prepare_workload()`, `dispatch_workload()`, `complete_current_workload()`, `workload_thread()`, `intel_vgpu_create_workload()`, `intel_vgpu_queue_workload()`. State pivots on `struct intel_vgpu_workload`, `scheduler->current_workload[]`, `submission.shadow[]`, `shadow_mm`, `shadow_bb`, and `wa_ctx`.
- Dependencies/integration: tightly coupled to i915 request/context machinery (`intel_context`, `i915_request`, ring helpers), GVT guest GPA/GMA translation, MM shadowing, MMIO context switching, and scheduler policy hooks. Uses notifier callbacks on engine context status to switch MMIO ownership between host and vGPU.
- Risks: heavy lock/wait choreography (`vgpu_lock`, `sched_lock`, `mmio_context_lock`, waitqueues, atomics) makes race handling central. Directly mutates page-directory scatterlist DMA addresses via `set_dma_address()`; file itself notes this is questionable. Error paths are numerous and partly asymmetrical. Guest context copying depends on hardware/gen quirks (eg. Broadwell page count special case, OA register preservation).
- Study notes: read as a pipeline: workload creation -> scan/shadow -> request alloc -> context/ring/WA prep -> submit -> notifier-driven schedule state -> guest context writeback -> cleanup. The duplicated `RING_CTX_OFF` macro later in file is notable but harmless preprocessor reuse.
