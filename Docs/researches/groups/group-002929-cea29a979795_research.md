## `sources/bpf-next/drivers/ntb/hw/mscc/ntb_hw_switchtec.c`
- **Purpose:** NTB hardware driver for Microsemi Switchtec PCIe switches. It implements `struct ntb_dev_ops` for memory windows, link state, doorbells, scratchpads, and crosslink mode, then registers via `class_interface` against `switchtec_class`.
- **Important symbols/config:** `struct switchtec_ntb` is the core state container tying `switchtec_dev` MMIO regions to NTB abstractions. Module params `max_mw_size` and `use_lut_mws` cap exposed MW size and enable LUT-backed windows. `shared_mw` is a DMA-coherent shared control block carrying `magic`, `link_sta`, `partition_id`, MW sizes, and scratchpads.
- **Dependencies:** Uses Linux NTB core (`linux/ntb.h`), PCI/MMIO helpers, IRQ APIs, workqueues, and Switchtec register layouts/types from `linux/switchtec.h`. Hardware behavior depends on NTB control/dbmsg register semantics, partition lock/configure/reset operations, and LUT/direct BAR programming.
- **Integration role:** Bridges Switchtec partitioned switch hardware into the generic NTB stack. `switchtec_ntb_add()` initializes partition pairing, requester-ID tables, optional crosslink setup, shared MW, db/message IRQs, and finally `ntb_register_device()`. Link coordination is partly software-defined through shared memory plus link messages (`MSG_LINK_*`).
- **Risks:** Heavy reliance on hardware state machines and exact MMIO ordering. `switchtec_ntb_mw_set_trans()` rejects misaligned addresses/sizes but still depends on peer-reported `mw_sizes`. Crosslink path rewires `mmio_peer_dbmsg` through a reserved LUT window, so setup failures can strand link/message routing. Cleanup of reserved LUT accounting is asymmetric and worth tracing carefully when studying reinit / remove paths.
- **Study notes:** Focus first on `switchtec_ntb_part_op()`, MW programming helpers (`*_mw_set_*`, `*_mw_clr_*`), `switchtec_ntb_init_crosslink()`, and link/message flow (`switchtec_ntb_link_status_update()`, `switchtec_ntb_message_isr()`). This file is both transport-facing and hardware-facing; the partition lock/configure sequence is the core invariant.

## `sources/bpf-next/drivers/ntb/msi.c`
- **Purpose:** Generic NTB MSI support library that reserves peer MWs for MSI writes, exposes descriptor setup, allocates local MSI IRQs, and lets peers trigger them by MMIO writes.
- **Important symbols/config:** `struct ntb_msi` stores mapped peer MWs plus valid address range (`base_addr`/`end_addr`) for local MSI descriptors. `ntb_msi_init()` maps the last outbound MW per peer. `ntb_msi_setup_mws()` sets the highest inbound MW for each peer to the local MSI target address. `struct ntb_msi_desc` is populated from `msi_desc->msg`.
- **Dependencies:** Depends on generic NTB peer MW APIs, Linux MSI descriptor APIs (`msi_descs_lock`, `msi_first_desc`, `msi_for_each_desc`), devres-managed mappings/IRQs, and PCI device MSI state.
- **Integration role:** Shared helper layer for NTB clients such as transport and test code. `ntbm_msi_request_threaded_irq()` binds an unused MSI IRQ to a callback and installs a `write_msi_msg` hook so descriptor changes propagate back to NTB users.
- **Risks:** `ntb_msi_setup_mws()` assumes the chosen MWs are available and alignable across all peers; it also clears translations on error, but the rollback loop uses `peer_widx = ntb_peer_highest_mw_idx(ntb, peer)` inside a loop over `i`, which is easy to misread and deserves verification. `ntb_msi_peer_trigger()` trusts `peer` and `addr_offset` to index the mapped peer MW correctly.
- **Study notes:** Read this alongside clients that exchange `struct ntb_msi_desc` over scratchpads or doorbells. The key design is “publish local MSI target via NTB-managed MW, then remote side writes descriptor data into that window”.

## `sources/bpf-next/drivers/ntb/ntb_transport.c`
- **Purpose:** Software queue-pair transport built on NTB MWs, doorbells, scratchpads, optional DMA engines, and optional MSI. It creates a bus (`ntb_transport`) for higher-level NTB clients and exposes queue APIs for send/receive.
- **Important symbols/config:** `struct ntb_transport_ctx` owns MWs, QPs, bus-facing client devices, and link work. `struct ntb_transport_qp` models one queue pair with TX/RX rings, handlers, DMA channels, MSI descriptors, stats, and offload thread state. Module params control MW cap, MTU, client count, DMA threshold/use, MSI use, and TX memcpy offload.
- **Dependencies:** Uses NTB core ops extensively (`mw_set_trans`, spads, doorbells, link events), DMAEngine APIs, debugfs, workqueues/tasklets, and optionally the NTB MSI helper (`CONFIG_NTB_MSI`).
- **Integration role:** This is the main generic NTB data plane. `ntb_transport_probe()` sizes MW/QP resources, optionally reserves one MW/doorbell bit for MSI, maps outbound MWs, initializes per-QP structures, sets NTB context callbacks, enables the link, and then coordinates a scratchpad-based capability handshake in `ntb_transport_link_work()`.
- **Risks:** Concurrency is dense: tasklets, delayed work, IRQs, DMA callbacks, and a TX offload kthread all touch QP state. Correctness depends on ring metadata in shared MW memory (`struct ntb_rx_info`, `struct ntb_payload_header`) and on ordering barriers before doorbell/MSI notification. There is duplicated accounting in RX/TX async paths (`qp->rx_async++` and `qp->tx_async++` occur both in submitters and wrappers), so stats are not obviously “operations completed”.
- **Study notes:** Start with the handshake path: `ntb_transport_link_work()`, `ntb_set_mw()`, `ntb_transport_setup_qp_mw()`, `ntb_qp_link_work()`. Then read the data path: `ntb_transport_tx_enqueue()` -> `ntb_process_tx()` -> `ntb_async_tx()` and `ntb_transport_rxc_db()` -> `ntb_process_rxc()`. MSI support is layered on top via scratchpad-published descriptors.

## `sources/bpf-next/drivers/ntb/test/Kconfig`
- **Purpose:** Declares selectable NTB test/debug clients: ping-pong, debug tool, raw performance test, and MSI test.
- **Important symbols/config:** `NTB_MSI_TEST` depends on `NTB_MSI`; the others are independent tristates. Help text makes these explicit as validation / debugging tools rather than production drivers.
- **Dependencies:** Consumed by Kbuild and tied to object selection in the sibling `Makefile`.
- **Integration role:** Enables optional client modules that exercise different slices of the NTB API surface.
- **Risks:** None in code logic here; main practical constraint is that enabling tests can expose unsafe or low-level interfaces through debugfs.
- **Study notes:** Use this file to understand intended user-facing roles of each `drivers/ntb/test/*` module.

## `sources/bpf-next/drivers/ntb/test/Makefile`
- **Purpose:** Kbuild mapping from NTB test Kconfig symbols to object files.
- **Important symbols/config:** `obj-$(CONFIG_NTB_PINGPONG)`, `CONFIG_NTB_TOOL`, `CONFIG_NTB_PERF`, `CONFIG_NTB_MSI_TEST`.
- **Dependencies:** Directly depends on the Kconfig symbols from the same directory.
- **Integration role:** Controls whether the test clients build as built-ins or modules.
- **Risks:** None beyond standard config/build selection.
- **Study notes:** Confirms there are four independently buildable test clients and no extra composite objects.

## `sources/bpf-next/drivers/ntb/test/ntb_msi_test.c`
- **Purpose:** Debug/test client demonstrating how to exchange NTB MSI descriptors between peers and trigger peer MSI interrupts through debugfs.
- **Important symbols/config:** `num_irqs` module param controls how many local IRQs/descriptors to allocate. `struct ntb_msit_ctx` contains per-peer descriptor arrays plus per-local-IRQ occurrence counters. `setup_work` performs MW setup and descriptor publication after link-up.
- **Dependencies:** Uses NTB core, NTB MSI helper APIs (`ntb_msi_init`, `ntb_msi_setup_mws`, `ntbm_msi_request_irq`, `ntb_msi_peer_trigger`), scratchpads for descriptor exchange, doorbells for peer notification, and debugfs for control/inspection.
- **Integration role:** Minimal reference client for MSI-over-NTB. Local descriptors are written into local spads; peer reads them after a doorbell and stores them in `nm->peers[peer].msi_desc`. Debugfs `trigger` then MMIO-fires the chosen peer descriptor.
- **Risks:** The `devm_kzalloc(&ntb->dev, struct_size(nm, peers, peers), ...)` allocation is suspicious: `struct_size()` expects a flexible-array member name, and the visible struct uses `peers[]`; the second `peers` argument as a count is plausible, but worth checking against actual macro usage. Peer descriptor publication is asynchronous and uses scratchpads as plain shared state, so stale/incomplete reads are possible if link state churns.
- **Study notes:** Focus on `ntb_msit_setup_work()`, `ntb_msit_db_event()`, and the debugfs interface creators. This file is a compact example of how the generic MSI helper is intended to be consumed.

## `sources/bpf-next/drivers/ntb/test/ntb_perf.c`
- **Purpose:** Performance measurement client that negotiates inbound/outbound NTB buffers with peers, then copies large test payloads through MWs using CPU or DMA and exposes results through debugfs.
- **Important symbols/config:** Module params `chunk_order`, `total_order`, `use_dma`, and `max_mw_size` shape workload and resource sizing. `struct perf_ctx` holds peer service state plus worker threads. `struct perf_peer` tracks negotiated inbound/outbound buffer translations. `enum perf_cmd` defines a tiny control protocol over messages or scratchpads.
- **Dependencies:** Uses NTB link/db/msg/spad/MW APIs, DMAEngine for optional copy, workqueues/completions/waitqueues, and debugfs. It can choose message registers first, then fall back to scratchpad+doorbell command transport in `perf_init_service()`.
- **Integration role:** Exercises both control-plane and data-plane NTB features. Peer setup is a handshake: exchange sizes, allocate inbound buffers, publish translations, map peer outbound windows, then run worker threads against the established mappings.
- **Risks:** DMA path maps outbound MMIO resources for DMA and assumes alignment from `is_dma_copy_aligned()`. Termination and cleanup are race-prone because test workers, service work, and link transitions all mutate peer state; `perf_terminate_test()` relies on `cancel_work_sync()` and wakeups to unwind. Scratchpad/message protocol has retry loops but minimal sequencing beyond “command slot must be free”.
- **Study notes:** Read control protocol first: `perf_cmd_send/recv`, `perf_service_work`, `perf_enable_service`. Then study the benchmark path: `perf_submit_test()`, `perf_thread_work()`, `perf_copy_chunk()`. Debugfs `run` and `threads_count` are the user entry points.

## `sources/bpf-next/drivers/ntb/test/ntb_pingpong.c`
- **Purpose:** Very small NTB validation client that continuously exchanges doorbells, scratchpad values, and message values with a selected peer, counting completed ping-pong cycles.
- **Important symbols/config:** `unsafe` allows operation even when NTB doorbell/spad ops are flagged unsafe. `delay_ms` inserts timer-based delay between response cycles. `struct pp_ctx` stores chosen inbound/outbound DB bits, peer selection masks, timer, and counter.
- **Dependencies:** Uses NTB link/doorbell/scratchpad/message APIs, hrtimer, atomic/spinlock helpers, and debugfs.
- **Integration role:** Sanity-check tool for basic connectivity and event delivery. `pp_find_next_peer()` chooses the next available peer by link bitmap and port numbering; `pp_ping()` writes count into peer scratchpad and message register, then rings the peer doorbell; `pp_pong()` observes the response and re-arms the timer.
- **Risks:** It assumes a specific doorbell-per-port mapping (`BIT_ULL(ntb_peer_port_number(...))`) and enough valid DB bits for all peers. Message and scratchpad observations are diagnostic rather than authoritative because the code acknowledges they may diverge.
- **Study notes:** Good first read for NTB event flow because it is tiny: `pp_setup()`, `pp_ping()`, `pp_pong()`, plus `pp_check_ntb()` for capability gating.

## `sources/bpf-next/drivers/ntb/test/ntb_tool.c`
- **Purpose:** General-purpose NTB debugfs tool exposing link, doorbell, scratchpad, message, and memory-window operations directly to userspace for ad hoc testing and scripting.
- **Important symbols/config:** `struct tool_ctx` models the local device plus peer-specific wrappers. `struct tool_mw`, `tool_msg`, and `tool_spad` abstract inbound/outbound resources. Many `tool_*_fops` provide uniform read/write wrappers over NTB ops.
- **Dependencies:** Uses NTB core APIs broadly, DMA-coherent allocation for inbound MWs, `ioremap_wc()` for outbound MWs, debugfs, waitqueues for event blocking, and proc-like text parsing helpers.
- **Integration role:** Exposes almost the whole visible NTB API surface in a filesystem-shaped debugger. The probe path initializes peer/resource descriptor arrays, binds NTB context callbacks, and then creates per-device/per-peer debugfs hierarchies.
- **Risks:** This is intentionally low-level and trusts userspace input. Memory-window translation setup and peer MW mapping allow arbitrary-sized mappings subject only to NTB alignment/limits. Some file mode choices in `tool_setup_dbgfs()` look inconsistent with implemented operations (`peer/link` and `peer/link_event` use write-only semantics with `0200`), so usability depends on knowing the intended commands.
- **Study notes:** Use as an API index: each file operation roughly corresponds to an NTB primitive. MW handling (`tool_setup_mw`, `tool_setup_peer_mw`) is especially useful for understanding inbound vs outbound translation semantics.

## `sources/bpf-next/drivers/nubus/Makefile`
- **Purpose:** Kbuild recipe for the NuBus subsystem core.
- **Important symbols/config:** Always builds `nubus.o` and `bus.o`; conditionally adds `proc.o` under `CONFIG_PROC_FS`.
- **Dependencies:** Tied to the NuBus core implementation files and procfs availability.
- **Integration role:** Declares the minimal vs procfs-extended NuBus build composition.
- **Risks:** None at code level.
- **Study notes:** Confirms procfs support is optional and separate from bus enumeration.

## `sources/bpf-next/drivers/nubus/bus.c`
- **Purpose:** Implements the Linux `bus_type` for NuBus devices and simple driver/device registration helpers.
- **Important symbols/config:** `nubus_bus_type`, `nubus_driver_register()`, `nubus_device_register()`, and `nubus_proc_show()`. `nubus_device_release()` also tears down functional-resource list entries belonging to the released board.
- **Dependencies:** Uses generic driver core (`struct bus_type`, `driver_register`, `device_register`), DMA mask setup, and the global `nubus_func_rsrcs` list defined elsewhere.
- **Integration role:** Provides the runtime bus that discovered NuBus boards attach to, letting `struct nubus_driver` probe/remove against `struct nubus_board`.
- **Risks:** `nubus_device_release()` walks the global `nubus_func_rsrcs` without visible locking, assuming teardown is serialized by device core / boot-time usage. DMA mask is hard-coded to 32-bit coherent DMA.
- **Study notes:** This file is intentionally thin; most interesting behavior is in how enumeration populates `struct nubus_board` and `nubus_func_rsrcs` before `nubus_device_register()` is called.

## `sources/bpf-next/drivers/nubus/nubus.c`
- **Purpose:** Core NuBus ROM parsing and bus enumeration logic for classic Macintosh systems. It scans slots, decodes bytelane-mapped ROM structures, builds board/resource objects, and optionally populates procfs metadata.
- **Important symbols/config:** `nubus_populate_procfs` controls deep procfs population. Low-level ROM walkers `nubus_get_rom()`, `nubus_move()`, `nubus_readdir()`, and helpers like `nubus_dirptr()` are fundamental. Global `nubus_func_rsrcs` stores discovered functional resources. `nubus_add_board()` performs per-slot parsing and registration.
- **Dependencies:** Uses arch-specific Macintosh environment (`MACH_IS_MAC`, `hwreg_present`, `nubus_slot_addr`), Linux device core, proc helpers declared in NuBus headers, and board/resource structs from `linux/nubus.h`.
- **Integration role:** Boot-time subsystem initializer. `nubus_init()` registers a parent device, scans slots 9..14, parses format blocks / resource directories, creates `nubus_board` devices, and records subordinate functional resources for drivers and procfs.
- **Risks:** Parsing trusts hardware ROM structure formats, signed 24-bit offsets, and bytelane maps; malformed ROMs can produce odd offsets and many warning paths exist. Resource discovery is deliberately permissive: unknown resources may still be exported to procfs, and duplicate/non-ascending resource IDs are only lightly sanitized.
- **Study notes:** Read in layers: bytelane/ROM primitives, generic directory walking, then board/functional-resource decoders. `nubus_add_board()` is the best top-level entry point for understanding enumeration.

## `sources/bpf-next/drivers/nubus/proc.c`
- **Purpose:** Procfs presentation layer for NuBus boards and ROM resources, mirroring the discovered resource tree under `/proc/bus/nubus`.
- **Important symbols/config:** `nubus_proc_add_board()`, `nubus_proc_add_rsrc_dir()`, `nubus_proc_add_rsrc_mem()`, and `nubus_proc_add_rsrc()` create directories/files. `struct nubus_proc_pde_data` stores either a ROM pointer+size or a tiny inline numeric resource.
- **Dependencies:** Depends on procfs, seq_file, NuBus resource walkers from `nubus.c`, and the global `nubus_populate_procfs` policy knob.
- **Integration role:** Optional observability/debug interface layered on top of the discovery phase. Files either dump raw ROM bytes through `nubus_seq_write_rsrc_mem()` or encode 24-bit scalar resource values directly.
- **Risks:** PDE private data allocations are not explicitly freed in this file, so lifetime depends on procfs teardown behavior. `nubus_proc_rsrc_show()` refuses to emit if `res_size > m->size`, which can truncate visibility for larger resources instead of streaming them incrementally.
- **Study notes:** This file is read-mostly infrastructure. The notable design choice is that unrecognized resources become empty files or raw bytes rather than parsed records.

## `sources/bpf-next/drivers/nvdimm/Kconfig`
- **Purpose:** Top-level configuration for libnvdimm and its consumers: PMEM block devices, BTT, PFN/DAX mappings, OF-backed pmem, RAMDAX, test builds, security tests, and key support.
- **Important symbols/config:** `LIBNVDIMM` gates the subsystem and selects `MEMREGION`. `BLK_DEV_PMEM`, `BTT`, `NVDIMM_PFN`, `NVDIMM_DAX`, `OF_PMEM`, `RAMDAX`, `NVDIMM_KEYS`, `NVDIMM_TEST_BUILD`, and `NVDIMM_SECURITY_TEST` control major personalities and infrastructure. Several options are `default LIBNVDIMM`.
- **Dependencies:** Requires 64-bit physical addresses, IOMEM, block layer, and for subfeatures various configs like `ZONE_DEVICE`, `OF`, `ENCRYPTED_KEYS`, `COMPILE_TEST`, `KMSAN`.
- **Integration role:** Defines build-time feature matrix and policy for the NVDIMM subsystem, including whether namespaces can surface as block devices, struct-page-backed PFN devices, or raw DAX devices.
- **Risks:** `NVDIMM_KMSAN` help text highlights a persistent capacity-stranding tradeoff when page metadata is stored in pmem. `RAMDAX` help explicitly warns about stealing 128K metadata space from memmap carveouts.
- **Study notes:** Read this before the Makefile and implementation files to understand which objects are always core vs conditioned on claims, PFN, security, and test infrastructure.

## `sources/bpf-next/drivers/nvdimm/Makefile`
- **Purpose:** Kbuild composition for the libnvdimm subsystem and related drivers.
- **Important symbols/config:** `libnvdimm.o` is assembled from `core.o`, `bus.o`, `dimm_devs.o`, `dimm.o`, `region*.o`, `namespace_devs.o`, `label.o`, `badrange.o`, and feature-conditioned objects like `claim.o`, `pfn_devs.o`, `dax_devs.o`, `security.o`. Standalone outputs include `nd_pmem.o`, `nd_btt.o`, `nd_e820.o`, `of_pmem.o`, `virtio_pmem.o`, `ramdax.o`.
- **Dependencies:** Mirrors the Kconfig symbols in the same directory. Test build pulls `../../tools/testing/nvdimm/test/iomap.o`.
- **Integration role:** Shows which files comprise the core bus library versus transport-specific / personality-specific drivers.
- **Risks:** None in logic; main research value is object composition.
- **Study notes:** `badrange.o` is always part of `libnvdimm.o`, so bad-range tracking is core subsystem behavior, not an optional addon.

## `sources/bpf-next/drivers/nvdimm/badrange.c`
- **Purpose:** Tracks platform-reported bad physical address ranges and converts overlaps into per-namespace `badblocks` entries for pmem regions.
- **Important symbols/config:** `struct badrange` is list+spinlock based. `badrange_add()` inserts or updates ranges; `badrange_forget()` removes/adjusts/splits entries over a cleared interval; `nvdimm_badblocks_populate()` projects stored badranges onto a specific namespace `range`.
- **Dependencies:** Uses list/spinlock primitives, `struct badblocks`, libnvdimm region/bus helpers (`walk_to_nvdimm_bus`, `is_memory`), and `range` helpers. Internal headers `nd-core.h` / `nd.h` provide subsystem types and lock guards.
- **Integration role:** Core reliability plumbing. Platform error discovery can feed global bad SPA ranges into `badrange`; later, pmem namespace initialization converts relevant overlaps into sector-level media error markers.
- **Risks:** `add_badrange()` drops the spinlock to allocate and then resumes, so list state may change between allocation and insertion; the code handles duplicates after relock, but ordering/coalescing is intentionally weak. `badrange_forget()` uses `alloc_and_append_badrange_entry(..., GFP_NOWAIT)` when splitting and ignores allocation failure, so a middle-clear on low memory can silently lose part of the surviving range.
- **Study notes:** Separate the two phases: storage of raw SPA intervals (`badrange_*`) and translation to namespace-relative sectors (`badblocks_populate()`, `__add_badblock_range()`). The code explicitly tolerates overlapping / duplicate raw ranges and resolves them only at consumption time.
