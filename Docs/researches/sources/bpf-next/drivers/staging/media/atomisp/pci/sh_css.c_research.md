# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css.c

Source group: `group-003330-1e7f4731e839`
Grouped report: `Docs/researches/groups/group-003330-1e7f4731e839_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css.c`

- **Purpose:** Central host-side control layer for AtomISP CSS. It owns CSS/global initialization, firmware loading, pipe/stream lifecycle, binary selection, host pipeline construction, SP/ISP startup and shutdown, queue/event plumbing, input-system configuration, and buffer enqueue/dequeue for preview, video, capture, copy, and YUV post-processing flows.

- **Important symbols/configuration:**
  - `struct sh_css my_css`: process-wide CSS state, including pipe registry and runtime knobs.
  - `struct sh_css_save my_css_save`: suspend/resume/save-restore state for MMU base, IRQ mode, loaded FW, env copy, and stream “seeds”.
  - `struct sh_css_stream_seed`: serialized enough stream/pipe config to rebuild streams after power events.
  - `hmm_buffer_record[]`: host-side tracking table that ties queued HMM buffer handles back to kernel pointers and buffer types.
  - Constants shaping behavior: `SP_PROG_NAME`, `REFCOUNT_SIZE`, `JPEG_BYTES`, `MAX_ACTIVE_STREAMS`, `MAX_HMM_BUFFER_NUM`, `SP_START_TIMEOUT_US`, `SP_SHUTDOWN_TIMEOUT_US`.
  - Default/config helpers: `ia_css_reset_defaults`, `ia_css_pipe_config_defaults`, `ia_css_pipe_extra_config_defaults`, `ia_css_stream_config_defaults`.
  - Main public lifecycle entry points: `ia_css_init/uninit`, `ia_css_load_firmware/unload_firmware`, `ia_css_start_sp/stop_sp`, `ia_css_pipe_create/destroy`, `ia_css_stream_create/start/stop/destroy/unload`.
  - Pipeline builders/loaders are split by mode: `load_*_binaries`, `create_host_*_pipeline`, `*_start`.

- **Dependencies visible here:**
  - Heavily coupled to AtomISP CSS internals: binary descriptors/search (`ia_css_binary*`, `ia_css_pipe_*binarydesc`), firmware/SP control (`sh_css_sp_*`, `ia_css_spctrl_*`), queueing (`ia_css_bufq_*`, `ia_css_queue_map`), resource manager (`ia_css_rmgr_*`), refcount/params, MMU/HMM, MIPI/isys/ifmtr, and low-level device access (`gpio`, `dma`, `irq`, `gp_device`, `mmu_device`).
  - Dual hardware generation paths are explicit throughout via `IS_ISP2401`, with distinct input-network setup (`sh_css_config_input_network_2400/2401`) and different assumptions for copy binaries, online input, and continuous buffers.

- **Integration role:**
  - This file is effectively the host-side orchestrator between driver-facing `ia_css_*` APIs and firmware/hardware execution.
  - It translates high-level stream/pipe configs into binary selection, SP pipeline stage graphs, input-system descriptors, queue mappings, and SP control messages.
  - It also mediates runtime data flow: host buffers are wrapped into `sh_css_hmm_buffer`, pushed into SP queues, then validated/unwrapped on dequeue; SP/ISYS events are decoded back into host-visible `ia_css_event`.

- **Risks / notable issues visible in this file:**
  - Global mutable state (`my_css`, `my_css_save`, `hmm_buffer_record[]`) shows no visible locking here; multistream/concurrent callers likely depend on external serialization.
  - Error-path complexity is high. `ia_css_pipe_create_extra()` frees `internal_pipe` on later config failure but does not visibly release the reserved pipe number from `my_css.all_pipes`, which risks stale registry state and `pipe_counter` leakage.
  - `ia_css_stream_destroy()` reuses loop variable `i` in the nested ISP2401 virtual-stream destroy loop, which can corrupt the outer pipe loop and skip cleanup.
  - `ia_css_pipe_enqueue_buffer()` acquires a buffer record before sending the PSYS “buffer enqueued” event; if that final event enqueue fails, the record is left acquired and can leak/stale.
  - Many code paths branch on pipe mode plus input mode plus `IS_ISP2401`; behavioral drift between preview/video/capture/yuvpp and 2400/2401 is a maintenance risk.
  - Several helpers assume internal binary metadata is present (`binary->info`, output format tables, crop fields); callers usually guard this, but the file relies heavily on those invariants.

- **Study notes:**
  - Read this file as four layers: global CSS/SP lifecycle, stream/pipe object lifecycle, binary selection, then host pipeline/stage construction.
  - The core execution path is: `ia_css_stream_create()` -> `sh_css_pipe_load_binaries()` -> `create_host_pipeline_structure()` -> `ia_css_stream_start()` -> `create_host_pipeline()` -> `sh_css_config_input_network_*()` -> `sh_css_pipe_start()`.
  - Continuous capture is implemented by synthesizing internal copy pipes and optionally pairing preview/video with a capture pipe; that logic lives mostly in `ia_css_stream_create()`, `preview_start()`, and `video_start()`.
  - ISP2401 differences are important: input-system descriptors are built in host code and pushed into `sh_css_sp_group`, while older paths rely more on RX/IFMTR configuration on the host.
  - Buffer/event handling is tightly coupled to SP thread IDs and queue IDs; `ia_css_pipeline_get_sp_thread_id()` and `ia_css_query_internal_queue_id()` are the key routing points to follow next.
