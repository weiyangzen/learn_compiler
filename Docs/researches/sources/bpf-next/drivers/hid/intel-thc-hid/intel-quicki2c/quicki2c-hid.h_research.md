# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-hid.h

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/client.c`
Purpose: core ISHTP client lifecycle and data path implementation: allocation/init/free, link/unlink to `ishtp_device`, firmware connect/disconnect, RX queue priming, TX submission, and IPC/DMA receive dispatch. Important symbols: `ishtp_cl_*` entry points, `recv_ishtp_cl_msg*`, `ipc_tx_send`, `ishtp_cl_send_msg_{ipc,dma}`, `ishtp_cl_establish_connection()`, state fields such as `host_client_id`, `fw_client_id`, flow-control credits, TX/RX ring lists, and DMA ack bookkeeping.

Dependencies/integration: uses HBM helpers from `hbm.c`, ring/DMA helpers declared in `client.h`, hardware read/write via `dev->ops`, and device-wide locks/lists from `ishtp_device`. Risks/study notes: heavy lock interplay (`device_lock`, `cl_list_lock`, per-client list locks) plus wait/wakeup state transitions make reset/removal races the main thing to trace; several error paths intentionally avoid dereferencing `cl` after possible FW reset, but there are also delicate list removals after unlocking in RX error paths that are worth reviewing for IRQ-context safety and lifetime assumptions.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/client.h`
Purpose: client-side constants, `struct ishtp_cl` definition, TX ring entry type, and public/internal APIs for client, ring, DMA, and request-block operations. Important configuration: default/max ring sizes, DMA slot size/threshold, and transfer-path constants `CL_TX_PATH_{DEFAULT,IPC,DMA}`.

Dependencies/integration: includes `ishtp-dev.h` and exposes the state carried across `client.c`, `hbm.c`, and DMA helpers. Risks/study notes: this struct is concurrency-heavy and mixes transport state, statistics, and lifetime ownership; understanding which fields are protected by which spinlock is essential because the header itself does not annotate locking rules.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/dma-if.c`
Purpose: shared DMA buffer management for ISHTP client transfers, including coherent RX/TX allocation and a slot allocator over the TX buffer. Important symbols: `ishtp_cl_alloc_dma_buf()`, `ishtp_cl_free_dma_buf()`, `ishtp_cl_get_dma_send_buf()`, and `ishtp_cl_release_dma_acked_mem()`.

Dependencies/integration: operates on DMA-related fields inside `struct ishtp_device`; consumed by client TX code and HBM DMA ACK handling. Risks/study notes: allocator is simple first-fit over a byte map of 4 KiB slots, so fragmentation and size type limits matter; `ishtp_cl_release_dma_acked_mem()` takes `uint8_t size`, which is notable because other paths move larger lengths and merits careful ABI/range review.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/hbm.c`
Purpose: host bus message protocol engine for ISHTP: startup/version handshake, firmware client enumeration/property discovery, connect/disconnect responses, flow-control accounting, DMA transfer/ACK protocol, fixed-client handling, and suspend/resume notifications. Important symbols: `ishtp_hbm_start_req()/wait()`, `ishtp_hbm_dispatch()`, `recv_hbm()`, `ishtp_hbm_cl_*`, DMA handlers, and fixed-client helpers `ishtp_send_suspend()/resume()`.

Dependencies/integration: sits between hardware IPC reads/writes and higher-level client code; drives `ishtp_device` state transitions, allocates FW client tables, queues loader work when `ISHTP_SUPPORT_CAP_LOADER` is advertised, and primes DMA negotiation. Risks/study notes: this file is the protocol state machine; main review targets are state validation during reset, ISR vs workqueue split in `recv_hbm()`, flow-control credit correctness, and DMA address/size validation.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/hbm.h`
Purpose: HBM wire-format definitions and protocol constants for ISHTP. Important configuration/symbols: timeouts, HBM version numbers, command opcodes, packed message structs (`ishtp_msg_hdr`, connect/disconnect/property/DMA/system-state payloads), fixed client addresses, and `enum ishtp_hbm_state`.

Dependencies/integration: shared ABI contract for `hbm.c`, `client.c`, loader code, and any hardware-facing message formatting. Risks/study notes: this is binary-layout sensitive code (`__packed`, bitfields, DMA structs), so endianness/layout assumptions are critical; `ishtp_hbm_hdr()` centralizes common header initialization.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/init.c`
Purpose: initializes `struct ishtp_device` runtime state and starts link-layer bring-up. Important symbols: `ishtp_device_init()` sets locks, waitqueues, lists, FIFO state, host-client bitmap reservation, HBM work item, and devm-managed firmware loader work; `ishtp_start()` waits for HBM start then sends `QUERY_SUBSCRIBERS`.

Dependencies/integration: minimal bootstrap layer atop `hbm.c`, `loader.c`, and `ishtp-dev.h`. Risks/study notes: initialization order matters because later IRQ/workqueue code assumes lists and waitqueues are live; reserving host client ID 0 is the visible convention tying back to HBM control traffic.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/ishtp-dev.h`
Purpose: main device-private declarations for the ISHTP bus/provider, including hardware ops, firmware client records, device state enums, queue sizes, and `struct ishtp_device`. Important symbols/configuration: IPC sizes, client-count limits, `enum ishtp_dev_state`, `struct ishtp_hw_ops`, DMA buffer fields, BH FIFO fields, work items, and timing helpers like `ishtp_secs_to_jiffies()`.

Dependencies/integration: foundational header included by client/HBM/loader code; it defines the shared state all other ISHTP files mutate. Risks/study notes: many subsystems share one struct without explicit ownership boundaries, so this is the map for lock/state reasoning; note the flexible trailing `hw[]` storage and function-pointer driven hardware abstraction.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/loader.c`
Purpose: host-side ISH firmware loading path introduced for newer platforms, using a loader client and DMA fragments. Important symbols: `loader_xfer_cmd()`, firmware filename selection in `request_ish_firmware()`, DMA fragment prep/release, manifest scanning/version extraction, and `ishtp_loader_work()` retry loop.

Dependencies/integration: invoked from HBM startup when loader capability bit is present; depends on `loader.h` wire structs, `hbm.h` loader client address, DMA coherent allocation, DMI data, firmware API, and `ishtp_write_message()`. Risks/study notes: correctness hinges on loader command/response matching, timeout/retry behavior, DMA fragment sizing, and firmware naming fallback order; DMI-derived CRC naming is a notable platform-selection mechanism.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/loader.h`
Purpose: firmware-loader protocol definitions, constants, manifest layout, and loader capability/address values. Important symbols: `union loader_msg_header`, query/fragment/start request/ack structs, `FRAGMENT_MAX_NUM`, `LOADER_MSG_SIZE`, timeout/retry constants, `ISHTP_SUPPORT_CAP_LOADER`, and manifest structs/signature.

Dependencies/integration: binary protocol contract used by `loader.c` and referenced from HBM startup. Risks/study notes: this is ABI-sensitive packed/endian-aware message design; `FRAGMENT_MAX_NUM` is derived from IPC payload size minus ISHTP header, so changes to transport framing would cascade here.

## `sources/bpf-next/drivers/hid/intel-thc-hid/Kconfig`
Purpose: Kconfig surface for the Intel Touch Host Controller stack and its QuickSPI/QuickI2C HID transport drivers. Important configuration: `INTEL_THC_HID` is the base tristate gated by `X86_64 && PCI && ACPI` and selects `SGL_ALLOC`; `INTEL_QUICKSPI` and `INTEL_QUICKI2C` depend on it.

Dependencies/integration: controls whether the THC core object and child transport modules are built. Risks/study notes: module split implies transport drivers cannot stand alone; help text documents hardware intent but visible config dependencies are fairly strict and platform-specific.

## `sources/bpf-next/drivers/hid/intel-thc-hid/Makefile`
Purpose: build composition for THC HID modules. Important configuration: `intel-thc.o` aggregates core THC pieces, `intel-quickspi.o` and `intel-quicki2c.o` aggregate transport-specific PCI/HID/protocol objects, and `ccflags-y += -I $(src)/intel-thc` exposes shared local headers.

Dependencies/integration: ties Kconfig symbols to object groups and defines how code in sibling directories shares the THC core include path. Risks/study notes: transport modules are deliberately layered on the common THC core rather than duplicating low-level hardware code.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/pci-quicki2c.c`
Purpose: PCI probe/remove/PM/IRQ orchestration for QuickI2C devices running HID-over-I2C on THC hardware. Important symbols: ACPI DSM/DSD readers, `quicki2c_get_acpi_resources()`, IRQ handlers, recovery path, DMA/report-buffer setup, `quicki2c_probe()`, and suspend/resume/freeze/restore/runtime PM methods.

Dependencies/integration: binds PCI THC devices to ACPI-described HIDI2C peripherals, configures THC I2C sub-IP and DMA, then hands protocol/HID work to `quicki2c-protocol.c` and `quicki2c-hid.c`. Risks/study notes: ACPI resource decoding and PM sequencing are the core complexity; runtime/hibernate paths explicitly save/restore sub-IP state because hardware lacks automatic register retention.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-dev.h`
Purpose: QuickI2C device IDs, ACPI/property constants, device state enums, ACPI parameter structs, platform capability data, and `struct quicki2c_device`. Important configuration: per-platform max detect sizes/delay limits, autosuspend defaults, supported I2C speed thresholds, and fields for HID descriptor/report buffers and reset waitqueue state.

Dependencies/integration: shared data model for QuickI2C PCI, protocol, and HID layers. Risks/study notes: multiple firmware/platform-derived parameters are cached here and later trusted by DMA/protocol code; the header defines the effective contract for how ACPI data drives THC timing configuration.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-hid.c`
Purpose: HID low-level driver shim that exposes QuickI2C devices to the Linux HID core. Important symbols: `quicki2c_hid_ll_driver`, `quicki2c_hid_probe()/remove()`, parse callback using cached report descriptor, raw request routing to protocol helpers, and `quicki2c_hid_send_report()` for input delivery.

Dependencies/integration: depends on `quicki2c_device` populated by PCI/protocol setup and uses runtime PM around synchronous HID requests. Risks/study notes: thin wrapper by design; correctness mainly depends on protocol functions and whether descriptor/report buffers are valid before HID registration.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-protocol.c`
Purpose: implements HIDI2C command encoding and transfer flows over THC DMA/PIO: power, device descriptor, report descriptor, get/set report, output report, and reset handling. Important symbols: `quicki2c_init_write_buf()`, `quicki2c_encode_cmd()`, `write_cmd_to_txdma()`, `quicki2c_get_device_descriptor()`, `quicki2c_get_report()`, `quicki2c_set_report()`, and `quicki2c_reset()`.

Dependencies/integration: sits under the HID ll-driver and over THC DMA helpers, using `struct hidi2c_*` layouts from the kernel HID-over-I2C headers. Risks/study notes: buffer length construction and packet validation are central; there are explicit fallbacks for devices with bad max input/output declarations, and reset recovery includes a manual read path if interrupt-based reset acknowledgment is missed.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quicki2c/quicki2c-protocol.h`
Purpose: small public protocol API for QuickI2C operations. Important symbols: power/report/reset/device-descriptor/report-descriptor function declarations.

Dependencies/integration: imported by the PCI driver and HID shim to keep transport logic in `quicki2c-protocol.c`. Risks/study notes: interface is intentionally narrow; semantic details like buffer ownership and returned lengths are defined only by the implementation.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/pci-quickspi.c`
Purpose: PCI/ACPI/IRQ/PM glue for QuickSPI HID-over-SPI devices over THC. Important symbols: per-platform `quickspi_driver_data`, ACPI DSM parsing in `quickspi_get_acpi_resources()`, reset/recovery logic, DMA setup, probe/remove/shutdown, and full system/runtime PM callbacks.

Dependencies/integration: configures THC SPI read/write engines from ACPI-provided opcodes/IO modes/frequency/LTR values, then delegates protocol/HID behavior to `quickspi-protocol.c` and `quickspi-hid.c`. Risks/study notes: this file carries more protocol-adjacent setup than QuickI2C because SPI transport parameters come from ACPI; watch state transitions around reset, interrupt trigger mode, and PM restore paths.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-dev.h`
Purpose: QuickSPI device IDs, ACPI function numbers, packet sizing constants, device state enum, driver-data struct, and `struct quickspi_device`. Important configuration: platform max packet sizes, performance limitation field masks, autosuspend default, and waitqueues/flags for reset, non-DMA interrupts, report-descriptor completion, and get/set report completion.

Dependencies/integration: shared state between the QuickSPI PCI driver, transport protocol, and HID shim. Risks/study notes: this header exposes a more asynchronous protocol model than QuickI2C, with several explicit completion waitqueues that later drive timeout behavior in `quickspi-protocol.c`.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-hid.c`
Purpose: HID low-level glue for QuickSPI devices. Important symbols: `quickspi_hid_ll_driver`, descriptor parse callback, runtime-PM-wrapped raw requests, `quickspi_hid_probe()/remove()`, and `quickspi_hid_send_report()`.

Dependencies/integration: registers the enumerated HIDSPI device with the HID core after PCI/protocol setup has fetched descriptors and allocated buffers. Risks/study notes: similarly thin to QuickI2C; request handling assumes protocol code manages synchronous completion and correct report framing.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-hid.h`
Purpose: public HID shim prototypes for QuickSPI. Important symbols: probe/remove/send-report declarations.

Dependencies/integration: minimal header used by QuickSPI PCI and protocol layers. Risks/study notes: no policy here; all behavior is in the `.c` file and underlying protocol code.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-protocol.c`
Purpose: HIDSPI protocol implementation over THC, including command DMA writes, device descriptor/report descriptor retrieval, power commands, reset flow, async input report classification, and get/set report completion handling. Important symbols: `write_cmd_to_txdma()`, `quickspi_get_device_descriptor()`, `quickspi_get_report_descriptor()`, `quickspi_set_power()`, `quickspi_handle_input_data()`, `reset_tic()`, `quickspi_get_report()`, and `quickspi_set_report()`.

Dependencies/integration: consumes THC DMA/PIO helpers, ACPI `_RST`, HIDSPI wire structs/macros from kernel headers, and completion flags/waitqueues from `quickspi_device`. Risks/study notes: asynchronous state machine is the key topic; report/response types are decoded from DMA-fed buffers, timeouts gate almost every command, and report payload handling intentionally strips/adds report IDs depending on HIDSPI framing.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-protocol.h`
Purpose: exported QuickSPI transport API and shared timeout constant. Important symbols: `QUICKSPI_ACK_WAIT_TIMEOUT`, report/get/set/power/reset declarations, and input-data handler prototype.

Dependencies/integration: public seam between PCI/HID layers and the QuickSPI protocol engine. Risks/study notes: like the QuickI2C header, it is a narrow API; most behavioral guarantees are implicit in the waitqueue-driven implementation.
