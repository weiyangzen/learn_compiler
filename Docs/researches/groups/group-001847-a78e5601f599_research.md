## `sources/bpf-next/drivers/gpu/host1x/bus.h`
Declares the host1x bus interface exposed to the rest of the driver stack: `host1x_bus_type`, `host1x_register()`, and `host1x_unregister()`. It depends only on forward declarations, so the integration point is bus registration from `dev.c`; study note: the real behavior lives elsewhere, so this header is purely ABI glue for host1x child-device enumeration.

## `sources/bpf-next/drivers/gpu/host1x/cdma.c`
Implements software-side command DMA queueing: push-buffer allocation/mapping, blocking waits, timeout bookkeeping, sync-queue cleanup, and submission lifecycle (`host1x_cdma_begin/push/push_wide/end/update`). Key state is `push_buffer.{pos,fence,size,dma}`, `host1x_cdma.event`, `sync_queue`, and timeout fields; it depends on hardware op wrappers from `dev.h`, job lifetime helpers, syncpoints, DMA/IOMMU APIs, and tracepoints. Integration role is central: channel submit code fills the push buffer here, while interrupt/worker paths call `update_cdma_locked()` to retire jobs. Risks/study notes: ring semantics are nontrivial (`fence == pos` means full), timeout recovery rewrites queued opcodes in place, and correctness relies on lock/completion ordering plus barriers like `wmb()`.

## `sources/bpf-next/drivers/gpu/host1x/cdma.h`
Defines the command-DMA data model: `push_buffer`, `buffer_timeout`, `enum cdma_event`, and `struct host1x_cdma`, plus conversion macros and public CDMA entry points. Dependencies are kernel sync primitives, lists/workqueues, and surrounding host1x types. This header is the shared contract between generic submit logic and SoC-specific CDMA backends; study note: `slots_used/free`, `first_get`, `last_pos`, and `timeout` are the fields most important for understanding submission and recovery.

## `sources/bpf-next/drivers/gpu/host1x/channel.c`
Owns channel allocation and lifetime: initializes the channel pool, allocates/free-tracks channels with a bitmap, exposes refcount helpers, and routes `host1x_job_submit()` into hardware-specific submit ops. Important symbols are `host1x_channel_list_init/free`, `host1x_channel_request()`, `host1x_channel_get_index()`, and `release_channel()`, with dependencies on `dev.h`, `job.h`, and CDMA init/deinit. Integration role: bridge from client-visible channel handles to per-channel CDMA state. Risk/study note: allocation bitmap and `kref` must stay consistent; failure paths clear the bitmap but do not undo any partial hardware init beyond what callers tolerate.

## `sources/bpf-next/drivers/gpu/host1x/channel.h`
Defines `host1x_channel_list` and `host1x_channel`, embedding `host1x_cdma` and per-channel locking/register state. Dependencies are minimal plus `cdma.h`. This is the structural interface shared by submit, debug, and device-management code; study note: `submitlock` serializes user submits independently of the deeper `cdma.lock`.

## `sources/bpf-next/drivers/gpu/host1x/context.c`
Implements host1x “memory context devices” used for IOMMU-isolated stream IDs: it creates per-context child `struct device`s from `iommu-map`, configures DMA/IOMMU properties, and allocates/reuses contexts per `(iommu_dev, pid)`. Important symbols are `host1x_memory_context_list_init/free`, `host1x_memory_context_alloc/get/put`; dependencies include DT, DMA/IOMMU helpers, and the context bus type. Integration role: later job submission can choose per-process stream IDs through these context devices. Risks/study notes: probe fails hard if context devices exist but lack IOMMU mapping, and ownership matching is only by `pid` plus same `iommu_dev`, so read this with the hidden `struct host1x_memory_context` definition in mind.

## `sources/bpf-next/drivers/gpu/host1x/context.h`
Declares the memory-context list wrapper and the exported `host1x_context_device_bus_type`, with `CONFIG_IOMMU_API` stubs when disabled. Integration role is feature-gating context support at compile time. Study note: visible here are only list-level APIs; actual context object layout is elsewhere.

## `sources/bpf-next/drivers/gpu/host1x/context_bus.c`
Registers the dedicated `host1x-context` bus at `postcore_initcall` time and exports the bus type. Dependencies are just the driver core. Integration role: gives the synthetic context devices from `context.c` a stable bus namespace; risk is minimal, but there is no unregister path because it is expected to live for system lifetime.

## `sources/bpf-next/drivers/gpu/host1x/debug.c`
Builds debugfs and dump paths for host1x: generic formatted output helpers, syncpoint/channel enumeration, runtime-PM guarded register dumps, and global knobs like `trace_cmdbuf` and forced-timeout variables. It depends on `debugfs`, runtime PM, hardware debug ops, and channel lookup helpers. Integration role: human-facing observability layer over syncpoints, channels, FIFO/CDMA state, and SoC-specific debug hooks. Study note: forced-timeout variables are created here but their consumers are not visible in this subset.

## `sources/bpf-next/drivers/gpu/host1x/debug.h`
Defines the small output abstraction used by debug code (`struct output`, `write_to_seqfile`, `write_to_printk`) and declares debug entry points plus `host1x_debug_trace_cmdbuf`. Integration role is decoupling formatting from the destination sink. Risk/study note: output buffer is fixed at 256 bytes, so longer formatted strings depend on callers staying modest.

## `sources/bpf-next/drivers/gpu/host1x/dev.c`
This is the core platform driver: SoC match tables and `host1x_info` descriptors, IOMMU policy/attachment, register mapping, IRQ discovery, init ordering (clock, resets, cache, channels, contexts, syncpoints, interrupts, debug, bus registration, child population), runtime PM suspend/resume, and module init/exit. Key configuration is in the per-SoC `host1x_info` tables and SID/VM tables; dependencies span nearly every local subsystem plus Tegra reset/clock/OPP/DT infrastructure. Integration role is the root of the host1x controller and common policy layer over all hardware generations. Risks/study notes: IOMMU policy is nuanced and ABI-driven, suspend/resume behavior differs by SoC (`skip_reset_assert`, hypervisor/common regions), and virtualization tables are permissive by default (`0xff` access masks).

## `sources/bpf-next/drivers/gpu/host1x/dev.h`
Defines the main host1x object model and operation tables: channel, CDMA, pushbuffer, debug, syncpoint, and interrupt backends; `host1x_info`; `host1x`; MMIO helpers; and inline wrappers that dispatch to SoC-specific ops. Dependencies include IOMMU/IOVA, platform/reset, and all local subsystem headers. Integration role: this is the central contract between generic code and templated hardware backends. Study note: understanding `host1x_info` and the inline `host1x_hw_*` wrappers makes the rest of the code much easier to read.

## `sources/bpf-next/drivers/gpu/host1x/fence.c`
Implements `dma_fence` objects backed by syncpoint thresholds. Important behavior is in `host1x_syncpt_fence_enable_signaling()`, `host1x_fence_signal()`, timeout work, and `host1x_fence_create/cancel`; it depends on syncpoint expiration checks and interrupt queue management. Integration role: turns host1x progress into standard Linux fence objects for async completion and wait paths. Risks/study notes: reference ownership is intentionally split across caller, interrupt path, and timeout path; `atomic_xchg(&signaling, 1)` is the race-resolution mechanism to study.

## `sources/bpf-next/drivers/gpu/host1x/fence.h`
Defines `host1x_syncpt_fence` and `host1x_fence_list`, including the embedded `dma_fence`, timeout work, threshold, and list linkage. Integration role is data sharing between syncpoint/interrupt/fence code. Study note: `atomic_t signaling` exists solely to arbitrate timeout vs interrupt completion.

## `sources/bpf-next/drivers/gpu/host1x/hw/cdma_hw.c`
Provides the SoC-agnostic-but-compiled-per-generation hardware backend for CDMA: restart opcode placement, DMA start/flush/stop, timeout restart, teardown/freeze/resume, timeout handler, and op table instances. Dependencies are register macros selected by `HOST1X_HW`, generic CDMA state, syncpoints, debug, and common MMIO wrappers. Integration role: concrete implementation behind `host1x_cdma_ops` and `host1x_pushbuffer_ops`. Risks/study notes: behavior changes materially with `HOST1X_HW` conditionals; timeout recovery touches MLOCKs, channel teardown, and syncpoint replay, so this file is the hardware half of the logic started in `cdma.c`.

## `sources/bpf-next/drivers/gpu/host1x/hw/channel_hw.c`
Implements hardware-specific job programming: translating waits, setclass/stream-ID setup, gather submission, syncpoint base synchronization, gather filtering, MLOCK handling, and final submit sequencing with fences. Key symbols are `submit_wait`, `submit_setclass`, `submit_gathers`, `channel_program_cdma`, and `channel_submit`; dependencies include opcodes, syncpoints, fences, CDMA, IOMMU stream IDs, and tracepoints. Integration role: this is where a prepared `host1x_job` becomes actual push-buffer opcodes. Risks/study notes: the >=6 path is much more complex due to stream IDs and MLOCKs; prefence handling and idle-fence increments are easy places to misread.

## `sources/bpf-next/drivers/gpu/host1x/hw/debug_hw.c`
Contains shared opcode decoding and gather dump helpers for hardware debug output, then includes a generation-specific debug file and exports `host1x_debug_ops`. Dependencies are debug output helpers, job/CDMA structures, and register/opcode definitions selected by `HOST1X_HW`. Integration role: generic parser for push-buffer contents used by debugfs and timeout dumps. Study note: `show_channel_command()` is the compact opcode reference for this driver subset.

## `sources/bpf-next/drivers/gpu/host1x/hw/debug_hw_1x01.c`
Implements debug register dumps for older host1x generations: active/waiting channel state, DMA pointers, command FIFO peeking, and MLOCK ownership reporting via sync registers. Dependencies are 1x01-style channel/sync register macros. Integration role: backend for `host1x_debug_ops` when `HOST1X_HW < 6`. Risk/study note: FIFO peek logic manually walks circular buffers and is sensitive to register layout macros.

## `sources/bpf-next/drivers/gpu/host1x/hw/debug_hw_1x06.c`
Implements debug register dumps for Tegra186+ generations: 64-bit DMA pointers, CMDP state, hypervisor-based CMDFIFO peek, and placeholder MLOCK reporting. Dependencies are VM and hypervisor register headers. Integration role: modern debug backend for `host1x_debug_ops`. Study note: `host1x_debug_show_mlocks()` is intentionally unimplemented here, so debug parity with older SoCs is incomplete.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x01.c`
Selects hardware generation 1 by defining `HOST1X_HW 1`, including the templated backend `.c` files, and wiring the resulting op tables in `host1x01_init()`. Integration role: compile-time specialization for Tegra20/Tegra30. Study note: almost all behavior comes from included template files, not this wrapper.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x01.h`
Small declaration header for `host1x01_init()`. Integration role is only to let `dev.c` bind Tegra20/30 to the right init function.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x01_hardware.h`
Aggregates the 1x01 register/uclass/opcode headers. Integration role: single include point consumed by the templated backend sources. Study note: this pattern repeats for every hardware generation.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x02.c`
Same wrapper pattern as 1x01, but for `HOST1X_HW 2` / Tegra114 and its op-table binding. Integration is compile-time specialization; study note: behavior differences come from included headers and `#if HOST1X_HW >= 2` code paths.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x02.h`
Declares `host1x02_init()`. Pure binding surface for the SoC match table.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x02_hardware.h`
Aggregates Tegra114 register/uclass/opcode headers for the template backends. Study note: adds `hw_host1x02_*` definitions used by `HOST1X_HW 2` conditionals.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x04.c`
Wrapper for `HOST1X_HW 4` / Tegra124: includes templated backends and installs the resulting op tables. Integration role is the same generation-binding mechanism as other `host1x0x.c` files.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x04.h`
Declares `host1x04_init()`. No behavior beyond linkage.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x04_hardware.h`
Aggregates Tegra124 register/uclass/opcode headers. Study note: this generation introduces channel-control gather filtering used by `channel_hw.c`.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x05.c`
Wrapper for `HOST1X_HW 5` / Tegra210 with the same include-and-bind pattern. Integration role: expose Tegra210-specific register maps and conditionals through generic backends.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x05.h`
Declares `host1x05_init()`. Pure interface header.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x05_hardware.h`
Aggregates Tegra210 register/uclass/opcode headers. Study note: near-identical to 1x04 at the visible level.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x06.c`
Wrapper for `HOST1X_HW 6` / Tegra186. Integration role: enables the modern VM/hypervisor register layout and >=6 conditional paths across CDMA/channel/debug/syncpoint/intr backends.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x06.h`
Declares `host1x06_init()`. Interface only.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x06_hardware.h`
Aggregates Tegra186 channel/uclass/VM/hypervisor/opcode headers. Integration role: pulls in the separate VM-space register model needed by post-Tegra186 code.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x07.c`
Wrapper for `HOST1X_HW 7` / Tegra194 with the templated backend inclusion pattern. Study note: behavior changes are driven mainly by register maps and syncpoint count/absence of bases from `dev.c`.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x07.h`
Declares `host1x07_init()`. Pure linkage surface.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x07_hardware.h`
Aggregates Tegra194 channel/uclass/VM/hypervisor/opcode headers. Integration role: generation-specific hardware description for the shared backend code.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x08.c`
Wrapper for `HOST1X_HW 8` / Tegra234, again binding templated backend code into op tables. Integration role: unlocks common-register support and newer hypervisor/common paths referenced elsewhere.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x08.h`
Declares `host1x08_init()`. Interface only.

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x08_hardware.h`
Aggregates Tegra234 uclass/VM/hypervisor/common/opcode headers. Study note: this is the first visible generation with separate `common` register definitions.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x01_channel.h`
Defines older channel register offsets and field helpers (`DMASTART`, `DMAPUT`, `DMAGET`, `DMAEND`, `DMACTRL`, FIFO status). Dependencies are only basic types/bitops through enclosing headers. Integration role: feeds template backends for Tegra20/30. Risk/study note: these helper macros encode ABI-critical register layout and are easy to drift from hardware docs.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x01_sync.h`
Defines Tegra20/30 sync register offsets and field extraction helpers: syncpoints, threshold interrupts, wait bases, command FIFO peek, CBREAD/CBSTAT, MLOCK owners, and CPU increments. Integration role: hardware description for interrupt, debug, and syncpoint backends. Study note: many generic algorithms in `intr_hw.c` and `debug_hw_1x01.c` are thin wrappers around these macros.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x01_uclass.h`
Defines older host1x uclass register offsets and field encoders for syncpoint increment/wait, wait-base operations, indirect register access, and load-syncpt-base. Integration role: opcode construction support used via `opcodes.h`. Risk/study note: there is a duplicate `#define HOST1X_UCLASS_INDOFF_INDROFFSET_F(v)` near the end; harmless if identical, but it is a maintenance smell.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x02_channel.h`
Tegra114 channel register definitions, largely matching 1x01 with updated FIFO empty bit interpretation. Integration role is the hardware register layer for `HOST1X_HW 2`. Study note: subtle bitfield differences justify separate headers even when offsets look similar.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x02_sync.h`
Tegra114 sync register definitions; very similar to 1x01 but with widened channel/FIFO field widths and matching offsets. Integration role: shared interrupt/debug/syncpoint backend support for `HOST1X_HW 2`.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x02_uclass.h`
Tegra114 uclass field definitions, adding visible support for `LOAD_SYNCPT_PAYLOAD_32` and `WAIT_SYNCPT_32`. Integration role: enables the wider wait path used in `submit_wait()` for `HOST1X_HW >= 2`. Study note: also contains the duplicate `INDROFFSET_F` macro pattern.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x04_channel.h`
Tegra124 channel register definitions, adding `CHANNELCTRL` and `KERNEL_FILTER_GBUFFER`. Integration role: backs gather-filter programming in `channel_hw.c` for mid-generation hardware.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x04_sync.h`
Tegra124 sync register definitions with significantly moved offsets versus older SoCs. Integration role: required for generic backends to keep working despite a new register map. Study note: wait-base support still exists here, unlike newer generations.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x04_uclass.h`
Tegra124 uclass definitions, essentially like Tegra114 with 32-bit wait payload support. Integration role: opcode helper base for `HOST1X_HW 4`.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x05_channel.h`
Tegra210 channel register definitions, nearly matching 1x04 including gather-filter support. Integration role is the register contract for `HOST1X_HW 5`.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x05_sync.h`
Tegra210 sync register definitions, very close to 1x04. Integration role: backend register map for interrupt/debug/syncpoint logic.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x05_uclass.h`
Tegra210 uclass definitions with the same visible opcode field layout as 1x04/1x02. Integration role: opcode construction for `HOST1X_HW 5`.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x06_channel.h`
Minimal Tegra186+ channel header defining only `HOST1X_CHANNEL_SMMU_STREAMID`. Integration role: supplements the VM register header for stream-ID programming in `channel_hw.c`. Study note: the rest of the channel register set moved to `hw_host1x06_vm.h`.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x06_hypervisor.h`
Defines Tegra186 hypervisor-space registers for syncpoint protection, gather filtering, CMDFIFO peeking, and ICG override. Integration role: modern debug, protection, and virtualization-table setup helpers.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x06_uclass.h`
Tegra186 uclass field definitions. Important change versus older generations is wider syncpoint index/condition encoding (`INDX` 10 bits, `COND` shifted by 10). Integration role: required for correct opcode packing on SoCs with more syncpoints.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x06_vm.h`
Defines Tegra186 VM-space channel/syncpoint register offsets and bit macros. Integration role: main register ABI for CDMA, interrupt, and syncpoint backends on Tegra186+. Study note: `HOST1X_SYNC_SYNCPT_CH_APP` is what enables per-channel syncpoint protection in `syncpt_hw.c`.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x07_channel.h`
Minimal Tegra194 channel supplement defining `HOST1X_CHANNEL_SMMU_STREAMID`. Integration role mirrors the 1x06 version.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x07_hypervisor.h`
Tegra194 hypervisor register definitions for syncpoint protection, kernel gather filtering, CMDFIFO peek, and ICG override. Integration role: same class of modern support as 1x06, with SoC-specific addresses.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x07_uclass.h`
Tegra194 uclass definitions; visible layout matches Tegra186. Integration role: opcode packing for `HOST1X_HW 7`.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x07_vm.h`
Tegra194 VM-space register definitions. Integration role: register ABI for CDMA/interrupt/syncpoint backends, with notable differences like no syncpoint-base registers in this visible header. Study note: this lines up with `host1x07_info.nb_bases = 0`.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x08_channel.h`
Minimal Tegra234 channel supplement defining `HOST1X_CHANNEL_SMMU_STREAMID`. Used by channel submit code for stream-ID programming.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x08_common.h`
Defines Tegra234 common-register offsets for per-engine MLOCK registers (`OFA`, `NVJPG1`, `VIC`, `NVENC`, `NVDEC`, `NVJPG`). Integration role: timeout recovery uses these in `timeout_release_mlock()`.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x08_hypervisor.h`
Defines Tegra234 hypervisor registers for syncpoint protection, per-channel MLOCK enable, and kernel gather filtering. Integration role: new hypervisor layout backing protection/filter setup.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x08_uclass.h`
Tegra234 uclass definitions, matching the modern wide-index format. Integration role: opcode helper layer for `HOST1X_HW 8`.

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x08_vm.h`
Tegra234 VM-space register definitions, adding `HOST1X_SYNC_SYNCPT_INTR_DEST` and in-header `HOST1X_CHANNEL_SMMU_STREAMID`. Integration role: enables interrupt destination programming in `intr_hw.c` and the broader modern register model.

## `sources/bpf-next/drivers/gpu/host1x/hw/intr_hw.c`
Implements the hardware interrupt backend: threshold ISR, grouped-status traversal, disable/ack logic, host-sync initialization, per-syncpoint threshold programming, and op-table export. Dependencies are sync register macros selected by `HOST1X_HW` and generic interrupt completion code in `intr.c`. Integration role: low-level interrupt control behind `host1x_intr_ops`. Risks/study notes: 32-bit vs 64-bit register walking differs by SoC, especially Tegra186/194 misalignment handling.

## `sources/bpf-next/drivers/gpu/host1x/hw/opcodes.h`
Defines helpers to build host1x command words and host-class payloads: waits, base loads, indirect register access, gathers, stream IDs, payloads, and MLOCK acquire/release. It depends on the active generation’s uclass macros. Integration role: canonical opcode construction layer used by channel and CDMA code. Study note: this file is the best compact map from high-level submission concepts to raw push-buffer words.

## `sources/bpf-next/drivers/gpu/host1x/hw/syncpt_hw.c`
Implements the hardware syncpoint backend: restoring state, reading wait bases, atomic loading of `min_val`, CPU increment register writes, channel assignment for syncpoint protection, and protection enablement. Dependencies are register macros and generic syncpoint state from `syncpt.h`. Integration role: concrete `host1x_syncpt_ops` behind all syncpoint management. Risks/study notes: `syncpt_load()` uses `atomic_cmpxchg` to keep `min_val` coherent under races, and wait-base support intentionally compiles out for `HOST1X_HW >= 7`.

## `sources/bpf-next/drivers/gpu/host1x/intr.c`
Manages higher-level syncpoint fence queues and IRQ registration: ordered insertion by threshold, hardware threshold reprogramming, removal, interrupt-driven fence signaling, and init/start/stop orchestration. Dependencies are `fence.h`, `intr_hw.c` ops, syncpoints, clocks, and the driver core. Integration role: software policy layer above raw interrupt status registers. Risks/study notes: list ordering determines which threshold is programmed into hardware; every fence operation must preserve that invariant.

## `sources/bpf-next/drivers/gpu/host1x/intr.h`
Declares IRQ data and interrupt-management entry points, plus fence add/remove helpers. Integration role: shared interface between fence/syncpoint code and hardware interrupt backends.

## `sources/bpf-next/drivers/gpu/host1x/job.c`
Implements host1x job construction and memory preparation: alloc/free, gather/wait recording, pinning reloc targets and gathers, optional gather-copy firewall validation, relocation patching, unpinning, and debug dumping. Important symbols are `host1x_job_alloc`, `host1x_job_pin/unpin`, `copy_gathers()`, `validate()`, and `do_relocs()`; dependencies include BO pin/mmap helpers, DMA/IOMMU APIs, syncpoints, and channel/job structures. Integration role: prepares a safe, DMA-addressable command stream before `channel_hw.c` emits gathers. Risks/study notes: firewall mode changes the trust model substantially, validation only understands a subset of opcodes, and multi-chunk mappings are rejected to preserve contiguous-address assumptions.

## `sources/bpf-next/drivers/gpu/host1x/job.h`
Defines the visible job command pieces: `host1x_job_gather`, `host1x_job_wait`, `host1x_job_cmd`, and unpin metadata, plus `host1x_job_dump()`. Integration role: this is the local command-stream vocabulary consumed by pin/submit logic. Study note: the full `struct host1x_job` lives elsewhere; this header only exposes the command payload slices.

## `sources/bpf-next/drivers/gpu/host1x/mipi.c`
Implements a tiny provider/consumer shim for Tegra MIPI calibration: global provider registration, request/free of a `tegra_mipi_device`, and passthrough helpers for enable/disable/start/finish calibration ops. Dependencies are DT phandles, platform devices, and `linux/tegra-mipi-cal.h`. Integration role: separate platform driver registered alongside host1x in `dev.c`. Risks/study notes: only one provider is supported globally, and request matching is strict on the provider node.

## `sources/bpf-next/drivers/gpu/host1x/syncpt.c`
Implements generic syncpoint lifecycle and software state: allocation/freeing with optional wait-base reservation, save/restore across PM, max/min tracking, CPU increment/wait APIs, fence-based waits, ID lookup, and VBLANK reservation release. Key symbols are `host1x_syncpt_alloc/request/put`, `host1x_syncpt_incr_max`, `host1x_syncpt_wait`, `host1x_syncpt_save/restore`, and lookup helpers; dependencies include the hardware syncpoint ops, fence/interrupt code, and tracepoints. Integration role: central synchronization primitive for every submission and completion path. Risks/study notes: `min_val`/`max_val` semantics are easy to confuse, reserved syncpoints 26/27 are SoC-policy-driven, and `host1x_syncpt_wait()` deliberately does not trust `dma_fence_wait_timeout()` alone to decide timeout vs completion.

## `sources/bpf-next/drivers/gpu/host1x/syncpt.h`
Defines `host1x_syncpt_base`, `host1x_syncpt`, the embedded fence list and lock flag, plus inline helpers for validity, max-checking, client-managed policy, idle detection, and `host1x_syncpt_set_locked()`. Integration role: shared state contract between syncpoint, interrupt, channel, and timeout-recovery code. Study note: `locked` is the mechanism used to reject future submits after a failed/timed-out job on a syncpoint.
