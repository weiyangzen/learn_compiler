## `sources/bpf-next/drivers/firmware/stratix10-rsu.c`
- Purpose: Stratix10/Agilex RSU client driver exposing firmware state and control through sysfs (`current_image`, `fail_image`, `state`, `retry_counter`, `dcmf*`, `spt*_address`, writable `reboot_image` and `notify`).
- Important symbols: `struct stratix10_rsu_priv` caches RSU status, DCMF version/status, retry values, and SPT addresses; `rsu_send_msg()` is the synchronous SVC path using `completion` + `mutex`; `rsu_send_async_msg()` wraps the async SVC API with retry/poll/done handling; callbacks decode SMCCC register returns into cached fields.
- Dependencies/integration: built on `linux/firmware/intel/stratix10-svc-client.h` and the Stratix10 service-layer command ABI; probe requests `SVC_CLIENT_RSU`, enables async service use, then preloads firmware state via `COMMAND_RSU_STATUS`, `COMMAND_RSU_DCMF_VERSION`, `COMMAND_RSU_DCMF_STATUS`, `COMMAND_RSU_MAX_RETRY`, and `COMMAND_RSU_GET_SPT_TABLE`.
- Risks/study notes: `stratix10_rsu_remove()` frees the channel but never removes the async client; several probe error paths free the channel and then continue issuing more commands, so later calls can run on a freed channel; later probe failures also miss `stratix10_svc_remove_async_client()`. Sentinels like `INVALID_DCMF_STATUS` and `INVALID_SPT_ADDRESS` gate sysfs reads rather than forcing probe failure.

## `sources/bpf-next/drivers/firmware/stratix10-svc.c`
- Purpose: core Stratix10 secure-service transport layer for synchronous and asynchronous SDM/secure-firmware calls, shared-memory allocation, per-client channels, and child device creation.
- Important symbols: `struct stratix10_svc_controller` owns channels, genpool, SMCCC invoke function, async controller, and global SDM serialization; `svc_normal_to_secure_thread()` maps service commands to Intel SIP SMC IDs and returns `stratix10_svc_cb_data`; async support is centered on `stratix10_svc_async_*()` plus transaction hashing and `(client_id, job_id)` packing macros.
- Dependencies/integration: depends on DT `method = "smc" | "hvc"`, Intel SIP/SMC headers, `gen_pool`, `kfifo`, `kthread`, `ida`, and `hashtable`; probe gets secure-world shared memory, creates the pool, initializes four named channels (`FPGA`, `RSU`, `FCS`, `HWMON`), initializes async support after firmware version check, and instantiates the RSU child platform device.
- Risks/study notes: `stratix10_svc_add_async_client()` behavior does not match its `use_unique_clientid` documentation and appears to reuse the common async channel when the flag says “unique”; `stratix10_svc_free_memory()` corrupts the global list if `kaddr` is not found (`list_del(&svc_data_mem)` on the list head); `stratix10_svc_send()` lazily creates a per-channel worker thread and `stratix10_svc_done()` tears it down after each transaction, so callers rely on strict request/response lifetimes.

## `sources/bpf-next/drivers/firmware/sysfb.c`
- Purpose: generic firmware-framebuffer handoff layer that inspects global `screen_info` and registers either a `simple-framebuffer` device or a legacy framebuffer platform device.
- Important symbols: global `pd`, `disabled`, and `disable_lock` coordinate one-time registration; `sysfb_disable()` can block future registration and unregister an existing device; `sysfb_handles_screen_info()` advertises whether `screen_info` is usable at all.
- Dependencies/integration: pulls parent PCI device from `screen_info_pci_dev()`, checks the PCI memory-enable bit, applies screen-info fixups and EFI quirks, then tries `sysfb_parse_mode()`/`sysfb_create_simplefb()` before falling back to `ega/vga/vesa/efi/platform-framebuffer`.
- Risks/study notes: only one global framebuffer device is managed here; legacy fallback is intentionally used when `simplefb` mode parsing fails, so mode compatibility logic in `sysfb_simplefb.c` is the key acceptance gate.

## `sources/bpf-next/drivers/firmware/sysfb_simplefb.c`
- Purpose: converts `screen_info` into `simplefb` platform data and resource ranges when firmware’s boot framebuffer matches a supported simplefb pixel layout.
- Important symbols: `sysfb_parse_mode()` only accepts VESA LFB or EFI and matches against `SIMPLEFB_FORMATS` with no alpha/transparency; `sysfb_create_simplefb()` assembles a 64-bit framebuffer base, computes the minimum required mapping length, and creates `simple-framebuffer` with `BOOTFB` memory resource.
- Dependencies/integration: consumed by `sysfb_init()` as the compatibility probe path before legacy framebuffer fallback; uses `simplefb_platform_data`, `screen_info`, and platform-device helpers.
- Risks/study notes: mode acceptance is intentionally strict; VBE `lfb_size` is shifted by 16 bits; resource construction guards against inaccessible VRAM base, undersized VRAM, and end-address overflow.

## `sources/bpf-next/drivers/firmware/tegra/Kconfig`
- Purpose: build-time gating for Tegra firmware transport pieces.
- Important symbols/configuration: `CONFIG_TEGRA_IVC` enables the Tegra inter-VM/inter-processor shared-memory protocol; `CONFIG_TEGRA_BPMP` enables the Boot and Power Management Processor driver, requires `ARCH_TEGRA`, `TEGRA_HSP_MBOX`, little-endian CPUs, and selects `TEGRA_IVC`.
- Dependencies/integration: this menu controls whether the Tegra BPMP IPC core and IVC transport objects from the local `Makefile` participate in the kernel build.
- Risks/study notes: `TEGRA_IVC` is directly user-visible only under `COMPILE_TEST`; `TEGRA_BPMP` is the top-level functional switch for the rest of the Tegra firmware subtree here.

## `sources/bpf-next/drivers/firmware/tegra/Makefile`
- Purpose: object composition for Tegra firmware drivers.
- Important symbols/configuration: `tegra-bpmp-y = bpmp.o`; SoC backends are selected per `CONFIG_ARCH_TEGRA_*`, with `bpmp-tegra186.o` reused for Tegra186/194/234/264 and `bpmp-tegra210.o` for Tegra210; `bpmp-debugfs.o` is optional under `CONFIG_DEBUG_FS`; `ivc.o` is built when `CONFIG_TEGRA_IVC` is enabled.
- Dependencies/integration: directly mirrors the Kconfig split between the generic BPMP core, SoC-specific transport backends, optional debugfs exposure, and standalone IVC transport code.
- Risks/study notes: the 186 backend is intentionally the shared implementation for multiple later SoCs, so SoC-specific differences must be encoded in data tables rather than source selection.

## `sources/bpf-next/drivers/firmware/tegra/bpmp-debugfs.c`
- Purpose: mirrors BPMP firmware debugfs entries into Linux debugfs using either in-band MRQ transactions (`MRQ_DEBUG`) or DMA-backed shared-memory transactions (`MRQ_DEBUGFS`).
- Important symbols: local `seqbuf` parses firmware directory encodings; `get_filename()` maps a Linux debugfs path back to BPMP-relative names; `mrq_debug_*()` implement open/read/write/close for in-band transport; `mrq_debugfs_*()` implement DMA address based read/write/dumpdir for shared-memory transport; `tegra_bpmp_init_debugfs()` selects the supported ABI and populates `/sys/kernel/debug/bpmp/debug`.
- Dependencies/integration: depends on `tegra_bpmp_transfer()`, BPMP ABI structs/macros, debugfs, DMA32 coherent buffers, and the core BPMP capability query `tegra_bpmp_mrq_is_supported()`.
- Risks/study notes: buffer sizes are fixed (`256`, `16K`, `128K`, `512K`) and may reject or truncate larger firmware trees/files; MRQ_DEBUGFS requests cast DMA addresses to `u32`, so the ABI is explicitly 32-bit-address oriented; `mrq_debug_write()` overwrites earlier write-loop errors with close status, which can mask the original failure.

## `sources/bpf-next/drivers/firmware/tegra/bpmp-private.h`
- Purpose: private backend interface between the generic BPMP core and SoC-specific transport implementations.
- Important symbols: `struct tegra_bpmp_ops` defines lifecycle hooks plus request/response readiness checks, ack/post operations, doorbell signaling, and optional resume reinitialization; exported backend tables are `tegra186_bpmp_ops` and `tegra210_bpmp_ops`.
- Dependencies/integration: included by `bpmp.c`, `bpmp-tegra186.c`, and `bpmp-tegra210.c`; the core dispatches all low-level IPC behavior through this vtable.
- Risks/study notes: this header is the contract boundary; differences in handshake semantics, interrupting, and reset recovery are isolated behind these hooks.

## `sources/bpf-next/drivers/firmware/tegra/bpmp-tegra186.c`
- Purpose: Tegra186-class BPMP transport backend using Tegra IVC queues plus mailbox doorbells, also reused for Tegra194/234/264.
- Important symbols: `struct tegra186_bpmp` stores shared-memory mappings for TX/RX and the mailbox client; `tegra186_bpmp_channel_init()` builds one-frame IVC channels from SoC offsets; `tegra186_bpmp_dram_init()` maps reserved DRAM, `tegra186_bpmp_sram_init()` allocates SRAM pool buffers, and `tegra186_bpmp_reset_channels()` drives the IVC reset handshake.
- Dependencies/integration: consumes `soc/tegra/ivc.h`, reserved-memory or `shmem` genpools from DT, mailbox/HSP infrastructure, and BPMP channel layout from the core’s `tegra_bpmp_soc` data.
- Risks/study notes: reset uses a busy loop over `tegra_ivc_notified()`; SRAM allocation and teardown are hard-coded to `4096`-byte halves; DRAM mode requires at least `8 KiB` reserved and splits it into TX/RX 4 KiB windows.

## `sources/bpf-next/drivers/firmware/tegra/bpmp-tegra210.c`
- Purpose: Tegra210 BPMP transport backend using MMIO “atomics”/arbiter semaphore registers plus LIC-triggered doorbells and an RX IRQ.
- Important symbols: channel state macros (`SL_SIGL`, `SL_QUED`, `MA_FREE`, `MA_ACKD`) encode the handshake; `tegra210_bpmp_channel_init()` asks BPMP for each channel base via trigger/result registers and maps a fixed `0x80` window; `rx_irq()` forwards completions to `tegra_bpmp_handle_rx()`.
- Dependencies/integration: uses platform MMIO რეს, IRQs named `"tx"` and `"rx"`, and BPMP SoC channel offsets supplied by the core.
- Risks/study notes: doorbell signaling depends on `irq_retrigger` being implemented by the TX IRQ chip; there is no backend `deinit` or `resume` hook, so reset/recovery is much thinner than the Tegra186 path.

## `sources/bpf-next/drivers/firmware/tegra/bpmp.c`
- Purpose: generic Tegra BPMP IPC core: phandle lookup, request/response transport, threaded and atomic MRQ submission, inbound MRQ dispatch, firmware probing, and optional clock/reset/power/debugfs child initialization.
- Important symbols: `tegra_bpmp_transfer_atomic()` uses the dedicated CPU TX channel under IRQ-disabled context; `tegra_bpmp_transfer()` allocates a threaded channel slot, writes the request, rings the doorbell, waits on completion, then reads and releases the slot; MRQ helpers include `tegra_bpmp_request_mrq()`, `tegra_bpmp_mrq_return()`, `tegra_bpmp_mrq_is_supported()`, and built-in ping/tag discovery during probe.
- Dependencies/integration: fully backend-driven through `struct tegra_bpmp_ops`; children are discovered via `nvidia,bpmp` phandles and local DT subnodes; feature init branches on `#clock-cells`, `#reset-cells`, and `#power-domain-cells`.
- Risks/study notes: on threaded transfer failure after slot allocation (`ring_doorbell` error or completion timeout), the code returns without clearing `threaded.allocated`/`threaded.busy` or releasing the semaphore, so channel capacity can leak permanently; inbound MRQ handlers execute while `bpmp->lock` is held, so handler design must avoid lock-recursive or sleeping behavior.

## `sources/bpf-next/drivers/firmware/tegra/ivc.c`
- Purpose: generic Tegra IVC queue implementation with frame-based shared-memory transport, DMA synchronization hooks, and a three-state reset handshake (`ESTABLISHED`, `SYNC`, `ACK`).
- Important symbols: cacheline-aligned `struct tegra_ivc_header` splits TX-owned and RX-owned state; `tegra_ivc_read_get_next_frame()`/`tegra_ivc_read_advance()` and `tegra_ivc_write_get_next_frame()`/`tegra_ivc_write_advance()` implement queue operations; `tegra_ivc_notified()` runs the reset state machine; `tegra_ivc_init()` validates alignment, non-overlap, frame sizing, and optional DMA mapping.
- Dependencies/integration: used by the Tegra186-class BPMP backend; relies on `iosys_map`, DMA APIs, and explicit memory barriers for correctness across potentially non-coherent peers.
- Risks/study notes: the code treats over-full queues as empty/full-safe conditions to harden against malformed peers; callers that pass `peer == NULL` skip DMA mapping/sync and must provide already-valid physical addresses and coherence behavior themselves; reset completion is not instantaneous and surfaces as `-EAGAIN` until both endpoints converge.

## `sources/bpf-next/drivers/firmware/thead,th1520-aon.c`
- Purpose: mailbox-based RPC helper library for the T-HEAD TH1520 always-on firmware, with exported init/deinit, generic RPC call, and power-resource update helpers.
- Important symbols: `struct th1520_aon_chan` owns mailbox channel, completion, serialized transaction state, and last ACK buffer; `th1520_aon_call_rpc()` stamps protocol version/service flags, sends the request, waits for ACK, and maps firmware error codes through `th1520_aon_to_linux_errno()`; `th1520_aon_power_update()` builds a packed PM request with big-endian resource/mode fields.
- Dependencies/integration: uses mailbox client APIs, protocol macros/types from `linux/firmware/thead/thead,th1520-aon.h`, and a mailbox channel named `"aon"`; intended as a library for other drivers rather than a standalone platform driver.
- Risks/study notes: only one RPC may be in flight per channel because responses are stored in a single `ack_msg` guarded by `transaction_lock`; ACK validation trusts `hdr->size` only enough to reject mismatched total size before copying; the firmware error-to-errno mapping is policy-heavy and includes non-obvious choices such as `NOTFOUND -> -EEXIST`.
