## `sources/bpf-next/drivers/nfc/st95hf/core.c`
Implements the ST95HF NFC transceiver’s main Linux NFC digital-layer driver over SPI. It owns probe/remove, protocol selection, RF on/off, request submission, IRQ handling, response parsing, and small controller-specific protocol workarounds such as WTX and ATS/FWI handling.

Important symbols/configuration:
- `ST95HF_SUPPORTED_PROT`, `ST95HF_CAPABILITIES` define digital-layer exposure.
- `cmd_array[]` is the controller command template table for echo, protocol select, register writes, field off, and WTX response.
- `struct st95hf_context` holds SPI context, NFC digital device, GPIO/regulator handles, current RF/framing state, callback state, and teardown synchronization.
- `st95hf_send_recv_cmd()` is the generic command serializer/modifier for `cmd_array[]`.
- `st95hf_select_protocol()`, `secondary_configuration_type4a/b()` encode per-tech bring-up.
- `st95hf_in_send_cmd()` wraps outbound NFC frames with ST95HF transport headers and arms async completion via IRQ.
- `st95hf_irq_thread_handler()` is the core async receive path; it handles WTX, error decoding, frame trimming, and completion callback dispatch.

Dependencies/integration:
- Relies on `spi.c` helpers for synchronous/asynchronous SPI exchange.
- Integrates with `net/nfc/digital` through `struct nfc_digital_ops`.
- Uses GPIO `"enable"`, optional regulator `"st95hfvin"`, SPI IRQ, and DT compatible `"st,st95hf"`.

Risks:
- `st95hf_irq_thread_handler()` uses `static bool wtx`; that state is shared across all device instances, not per-device.
- The ISO14443B post-select delay comment says 5-6 ms, but code sleeps 50-60 ms.
- Response handling assumes fixed trailer/error-byte layouts per RF tech; malformed/short frames would be fragile.
- `MAX_RESPONSE_BUFFER_SIZE` is fixed and coupled to SPI receive behavior.

Study notes:
- Follow the command flow: `in_configure_hw()` sets RF/framing, `in_send_cmd()` sends, hard IRQ wakes thread, thread calls `st95hf_spi_recv_response()`, then `st95hf_error_handling()` and `st95hf_response_handler()`.
- WTX support is implemented by reprogramming protocol select timing fields, replying asynchronously, then restoring defaults.

## `sources/bpf-next/drivers/nfc/st95hf/spi.c`
Provides the low-level SPI transport for ST95HF: command send, generic response receive, and special echo-response receive.

Important symbols/configuration:
- `st95hf_spi_send()` serializes a transmit transfer, optionally waits for IRQ-backed completion for `SYNC` requests, and protects SPI with `spi_lock`.
- `st95hf_spi_recv_response()` performs a two-stage read: first fetches the response header/length, then reads the remaining payload.
- `st95hf_spi_recv_echo_res()` is a 1-byte receive path for the echo command.

Dependencies/integration:
- Uses `struct st95hf_spi_context` from `spi.h`.
- Completion of sync sends depends on `core.c` IRQ handler calling `complete(&done)`.

Risks:
- No explicit receive-buffer size validation here; callers must provision enough space for decoded length.
- Length decoding depends on ST95HF header bits `0x60` for long frames, so parser correctness is hardware-protocol-critical.
- Sync send timeout is hardcoded to 1 second.

Study notes:
- Locking is split: `st95hf_spi_send()` waits with `spi_lock` held until IRQ completion, while receive helpers also take `spi_lock`; this is safe because sync completion only signals readiness, not data readout.

## `sources/bpf-next/drivers/nfc/st95hf/spi.h`
Header for the ST95HF SPI transport layer. It defines the wire-level basic commands, sync/async request type, SPI context, and exported helper prototypes.

Important symbols/configuration:
- Basic opcodes: `ST95HF_COMMAND_SEND`, `ST95HF_COMMAND_RESET`, `ST95HF_COMMAND_RECEIVE`.
- `struct st95hf_spi_context` contains `req_issync`, `spidev`, completion, and SPI mutex.
- `enum req_type { SYNC, ASYNC }`.

Dependencies/integration:
- Included by both ST95HF transport and core logic.
- Exposes the contract that sync requests are IRQ-completed through `done`.

Risks:
- Header shows that sync/asynchronous behavior is stateful in shared context; misuse would break concurrency semantics.

Study notes:
- This file is the narrow ABI between controller logic and transport logic.

## `sources/bpf-next/drivers/nfc/trf7970a.c`
Full-featured TI TRF7970A RFID/NFC transceiver driver. It implements both initiator and target modes, large controller register definitions, a runtime state machine, IRQ-driven TX/RX FIFO management, per-protocol framing setup, timeout recovery, and power/runtime PM integration.

Important symbols/configuration:
- `TRF7970A_SUPPORTED_PROTOCOLS` exposes MIFARE, 14443A/B, FeliCa, 15693, NFC-DEP.
- `enum trf7970a_state` is the central state machine for RF off, idle, TX FIFO draining, RX accumulation, EOF issuance, and listening.
- `struct trf7970a` stores device state, cached register values, TX/RX SKBs, timeout work, GPIO/regulator resources, and quirk flags.
- SPI/register helpers: `trf7970a_cmd()`, `trf7970a_read*()`, `trf7970a_write()`.
- RX gain handling: `trf7970a_update_rx_gain_reduction()` and `trf7970a_update_iso_ctrl_register()`.
- Data path: `trf7970a_send_cmd()`, `trf7970a_transmit()`, `trf7970a_fill_fifo()`, `trf7970a_drain_fifo()`, `trf7970a_irq()`, `trf7970a_timeout_work_handler()`.
- Mode configuration splits into initiator (`trf7970a_in_config_*`) and target (`trf7970a_tg_config_*`) logic.
- Probe parses DT properties such as `irq-status-read-quirk`, `en2-rf-quirk`, `clock-frequency`, `autosuspend-delay`, and `ti,rx-gain-reduction-db`.

Dependencies/integration:
- Hooks into `net/nfc/digital` via `trf7970a_nfc_ops`.
- Uses SPI, GPIOs `ti,enable[0/1]`, regulators `vin` and `vdd-io`, IRQs, delayed work, and PM runtime/system sleep hooks.
- Per-frame behavior depends on NFC digital-layer framing enums.

Risks:
- State/timeout/IRQ interaction is complex; correctness relies on `ignore_timeout` and mutex ordering.
- The driver peeks into outgoing payloads for T2T and ISO15693 semantics, so higher-layer framing assumptions are embedded here.
- Error handling often collapses diverse controller faults into `-EIO`, which can hide cause granularity.
- Large monolithic file with dense hardware policy makes regression-prone maintenance likely.

Study notes:
- Read top-of-file comments first; they explain the design constraints and many later special cases.
- Trace one initiator flow: `in_configure_hw()` -> `send_cmd()` -> IRQ/timeout-driven `drain_fifo()` -> `send_upstream()`.
- Trace one target flow separately; target framing intentionally delays some `ISO_CTRL` writes until response timing permits.

## `sources/bpf-next/drivers/nfc/virtual_ncidev.c`
Implements a virtual NCI device backed by a misc character device. It simulates an NFC controller by bridging user space reads/writes to the kernel NCI core.

Important symbols/configuration:
- `struct virtual_nci_dev` stores the `nci_dev`, a mutex, one buffered outbound SKB, waitqueue, and `running` flag.
- `virtual_nci_ops` exposes `.open`, `.close`, `.send` to the NCI core.
- Character device methods:
  - `virtual_ncidev_read()` drains the pending `send_buff` from kernel to userspace.
  - `virtual_ncidev_write()` injects user-provided bytes into `nci_recv_frame()`.
  - `virtual_ncidev_ioctl()` returns the NCI device index via `IOCTL_GET_NCIDEV_IDX`.
- `module_misc_device(miscdev)` registers `/dev/virtual_nci`.

Dependencies/integration:
- Integrates with `net/nfc/nci_core`.
- Simulates controller transport entirely in software; no bus or hardware resources.

Risks:
- `virtual_nci_send()` returns `-1` instead of a conventional errno like `-EBUSY`/`-EINVAL`.
- Only one outstanding `send_buff` is supported; additional sends are rejected.
- `wait_event_interruptible()` waits only on `send_buff`, not `running`; close/read interaction is minimal.

Study notes:
- This is useful as a harness for NCI stack testing and userspace NFC tooling without hardware.
- The misc file lifecycle allocates/registers a fresh NCI device per open.

## `sources/bpf-next/drivers/ntb/Kconfig`
Top-level Kconfig menu for the NTB subsystem. It defines the core framework and transport option, and includes hardware/test submenus.

Important symbols/configuration:
- `NTB`: tristate root option, depends on `PCI`.
- `NTB_MSI`: optional MSI interrupt forwarding support, depends on `PCI_MSI`.
- `NTB_TRANSPORT`: optional client transport layer.
- Includes `drivers/ntb/hw/Kconfig` and `drivers/ntb/test/Kconfig`.

Dependencies/integration:
- Governs build visibility for framework, hardware backends, tests, and transport client.

Risks:
- `NTB_MSI` explicitly requires hardware-driver support and an extra memory window; enabling it without matching backend support would not help clients.

Study notes:
- This file defines the layering: core framework first, then hardware backends, then clients/tests.

## `sources/bpf-next/drivers/ntb/Makefile`
Build orchestration for the NTB subsystem.

Important symbols/configuration:
- `obj-$(CONFIG_NTB) += ntb.o hw/ test/`
- `obj-$(CONFIG_NTB_TRANSPORT) += ntb_transport.o`
- `ntb-y := core.o`
- `ntb-$(CONFIG_NTB_MSI) += msi.o`

Dependencies/integration:
- Core NTB module is always `core.o`, optionally extended by `msi.o`.
- Hardware and test subdirectories are built only with `CONFIG_NTB`.

Risks:
- None beyond normal config coupling.

Study notes:
- Useful to identify compilation units and optional MSI extension points.

## `sources/bpf-next/drivers/ntb/core.c`
Implements the NTB framework bus and device/client registration layer. It is the subsystem glue between NTB hardware devices and NTB client drivers.

Important symbols/configuration:
- Registers a custom bus type `ntb_bus`.
- `__ntb_register_client()` / `ntb_unregister_client()` wrap client driver registration.
- `ntb_register_device()` / `ntb_unregister_device()` wrap NTB device lifecycle and release completion.
- Context plumbing: `ntb_set_ctx()`, `ntb_clear_ctx()`, plus event dispatchers `ntb_link_event()`, `ntb_db_event()`, `ntb_msg_event()`.
- Default topology helpers: `ntb_default_port_number()`, `ntb_default_peer_port_count()`, `ntb_default_peer_port_number()`, `ntb_default_peer_port_idx()`.

Dependencies/integration:
- Depends on `linux/ntb.h` interfaces like `ntb_dev`, `ntb_client`, validation helpers, topology enums, and context ops.
- Hardware drivers call `ntb_register_device()`.
- NTB clients register against the `ntb` bus and receive probe/remove callbacks through this framework.

Risks:
- Event callbacks run under `ctx_lock`; client callbacks must not violate locking assumptions.
- The framework assumes single-context ownership via `ntb_set_ctx()` and rejects rebinds.

Study notes:
- This file is the subsystem ABI anchor: hardware drivers implement `ntb_dev_ops`; client drivers implement `ntb_client_ops`.

## `sources/bpf-next/drivers/ntb/hw/Kconfig`
Kconfig aggregator for NTB hardware backends.

Important symbols/configuration:
- Sources AMD, IDT, Intel, EPF, and Microsemi/Switchtec backend Kconfigs.

Dependencies/integration:
- Pure inclusion layer beneath the top-level NTB menu.

Risks:
- None.

Study notes:
- Shows the supported hardware families in this subset.

## `sources/bpf-next/drivers/ntb/hw/Makefile`
Makefile aggregator for NTB hardware backends.

Important symbols/configuration:
- Conditionally builds `amd/`, `idt/`, `intel/`, `epf/`, and `mscc/`.

Dependencies/integration:
- Mirrors the hardware Kconfig choices.

Risks:
- None.

Study notes:
- Confirms directory-to-config mapping, e.g. `CONFIG_NTB_AMD` -> `amd/`.

## `sources/bpf-next/drivers/ntb/hw/amd/Kconfig`
Kconfig entry for the AMD NTB backend.

Important symbols/configuration:
- `NTB_AMD`: tristate, depends on `X86_64`.
- Help text scopes support to capable Zeppelin hardware.

Dependencies/integration:
- Builds the AMD PCIe NTB hardware driver when enabled.

Risks:
- Architecture-locked to x86_64.

Study notes:
- Small but important: platform support is intentionally narrow.

## `sources/bpf-next/drivers/ntb/hw/amd/Makefile`
Build rule for the AMD NTB backend.

Important symbols/configuration:
- `obj-$(CONFIG_NTB_AMD) += ntb_hw_amd.o`

Dependencies/integration:
- Single-object backend module.

Risks:
- None.

Study notes:
- Indicates the AMD driver is self-contained in one C file plus header.

## `sources/bpf-next/drivers/ntb/hw/amd/ntb_hw_amd.c`
AMD PCIe NTB hardware backend. It implements `ntb_dev_ops`, PCI/MMIO initialization, doorbells, scratchpads, memory windows, link/event handling, MSI/MSI-X/INTx setup, peer coordination via side-info registers, delayed heartbeat polling, and debugfs reporting.

Important symbols/configuration:
- `struct amd_ntb_dev` state is defined in the companion header and used pervasively here.
- `amd_ntb_ops` provides framework hooks for MWs, link, doorbells, and scratchpads.
- `amd_ntb_mw_set_trans()` programs translation/limit registers and verifies writes.
- Link management spans `amd_ntb_get_link_status()`, `amd_poll_link()`, `amd_link_is_up()`, and heartbeat work `amd_link_hb()`.
- Interrupt handling is split across `amd_handle_event()`, `amd_handle_db_event()`, `ndev_interrupt()`, and ISR setup/teardown helpers.
- Side-info helpers (`amd_set_side_info_reg()`, `amd_clear_side_info_reg()`, `amd_init_side_info()`) coordinate peer readiness.
- Probe/remove/shutdown sequence: PCI init -> device init -> side-info init -> `ntb_register_device()`; reverse on teardown.
- `dev_data[]` and `amd_ntb_pci_tbl[]` encode per-device MW layout and endpoint quirks.

Dependencies/integration:
- Implements the hardware side of the generic NTB framework from `drivers/ntb/core.c`.
- Uses PCI config space, BAR0 MMIO, peer MMIO window (`AMD_PEER_OFFSET`), MSI/MSI-X/INTx, delayed work, debugfs.
- PCI IDs cover multiple AMD/Hygon devices.

Risks:
- `ndev_mw_to_bar()` returns `ndev->dev_data->mw_idx << idx`; this looks like a bit-shift, not an index addition/mapping, and is worth scrutiny because BAR mapping correctness is fundamental.
- Several bounds checks use `idx > count` rather than `idx >= count`, allowing one-past-end indices.
- Link semantics depend on a combination of peer event bits and `SIDE_READY`; teardown/load races are explicitly handled but remain subtle.
- Interrupt mode fallback path complexity increases maintenance risk.

Study notes:
- Distinguish framework-visible state (`ntb_dev_ops`) from AMD-private coordination (`peer_sta`, side-info register, reserved highest DB bit).
- The reserved highest doorbell bit is used as a peer-driver unload signal, not as a client-visible doorbell.

## `sources/bpf-next/drivers/ntb/hw/amd/ntb_hw_amd.h`
Header for the AMD NTB backend. It defines register offsets/bitfields, read64/write64 portability helpers, device descriptors, vector structs, and the main `struct amd_ntb_dev`.

Important symbols/configuration:
- Register map constants: control, scratchpads, BAR translation/limit, doorbells, interrupt status/mask, peer window offset.
- Link decoding macros: `NTB_LNK_STA_SPEED()`, `NTB_LNK_STA_WIDTH()`.
- `read64`/`write64` compatibility wrappers when `readq`/`writeq` are unavailable.
- `struct ntb_dev_data` describes per-device MW count/index and endpoint flag.
- `struct amd_ntb_dev` stores topology, link state, masks, ISR metadata, MMIO pointers, scratchpad offsets, heartbeat work, and debugfs entries.

Dependencies/integration:
- Shared by `ntb_hw_amd.c`; includes `linux/ntb.h` and `linux/pci.h`.

Risks:
- Register/bitfield definitions are the hardware ABI; any mistake here would silently corrupt driver behavior.
- `AMD_PEER_OFFSET` underpins peer MMIO mapping and is heavily trusted by the C file.

Study notes:
- Read this first when studying `ntb_hw_amd.c`; it explains the hardware vocabulary the implementation uses.

## `sources/bpf-next/drivers/ntb/hw/epf/Kconfig`
Kconfig entry for the generic PCI endpoint-function NTB host-side driver.

Important symbols/configuration:
- `NTB_EPF`: tristate.
- Help text positions it as support for configurable endpoint-based NTB implementations.

Dependencies/integration:
- Enables the EPF host driver in `ntb_hw_epf.c`.

Risks:
- None in this file.

Study notes:
- This backend is conceptually different from vendor-fixed NTBs: it talks to a configurable endpoint-side NTB function.

## `sources/bpf-next/drivers/ntb/hw/epf/Makefile`
Build rule for the EPF NTB backend.

Important symbols/configuration:
- `obj-$(CONFIG_NTB_EPF) += ntb_hw_epf.o`

Dependencies/integration:
- Single-object backend.

Risks:
- None.

Study notes:
- Confirms implementation locality.

## `sources/bpf-next/drivers/ntb/hw/epf/ntb_hw_epf.c`
Host-side NTB backend for generic PCI endpoint-function NTB devices. It exposes NTB framework operations by commanding a peer endpoint over control registers, mapping bars for config/scratchpads/doorbells/MWs, and using MSI/MSI-X vectors for link and doorbell events.

Important symbols/configuration:
- Control-register protocol constants: `CMD_CONFIGURE_DOORBELL`, `CMD_CONFIGURE_MW`, `CMD_LINK_UP`, `CMD_LINK_DOWN`, status registers, MW/SPAD/DB metadata offsets.
- `struct ntb_epf_dev` stores the `ntb_dev`, command mutex, BAR map, discovered counts, mapped register windows, and current doorbell value.
- `ntb_epf_send_command()` is the synchronous command mailbox with polling timeout.
- `ntb_epf_ops` implements MW count/alignment/translation, scratchpads, link, doorbells, and peer MW address reporting.
- `ntb_epf_init_isr()` allocates MSI-X or MSI vectors, requests IRQs, then sends `CMD_CONFIGURE_DOORBELL`.
- `ntb_epf_init_pci()` maps BARs according to platform-specific `barno_map` tables (`j721e_map`, `mx8_map`, `rcar_barno`).
- PCI ID table matches TI J721E, NXP i.MX8, and Renesas R-Car style endpoints by vendor/device/class.

Dependencies/integration:
- Backend for the generic NTB framework in `drivers/ntb/core.c`.
- Depends on PCI interrupt vector APIs, control-register protocol implemented by the endpoint side, and BAR layout tables passed via `driver_data`.

Risks:
- `ntb_epf_mw_to_bar()` also checks `idx > ndev->mw_count` instead of `>=`.
- `ntb_epf_mw_set_trans()` ignores the return value of `ntb_epf_send_command()`.
- `ntb_epf_mw_clear_trans()` initializes `ret = 0` and never stores the command result before testing/logging it.
- `ntb_epf_deinit_pci()` unconditionally `pci_iounmap()`s `peer_spad_reg`; when it aliases inside `ctrl_reg`, that deserves care.

Study notes:
- This driver is split between generic NTB framework semantics and a custom MMIO command protocol; understanding the control register layout is key.
- Doorbell vector 0 is reserved for link events; remaining vectors map to NTB doorbells.

## `sources/bpf-next/drivers/ntb/hw/idt/Kconfig`
Kconfig entry for the IDT PCIe-switch NTB backend, with extensive hardware-preinitialization guidance.

Important symbols/configuration:
- `NTB_IDT`: tristate, depends on `PCI`, selects `HWMON`.

Dependencies/integration:
- Enables `ntb_hw_idt.o` when selected.
- Help text makes clear the hardware must already be partitioned/BAR-configured by EEPROM or BIOS before Linux enumeration.

Risks:
- The backend depends on out-of-band switch setup; misconfigured EEPROM/BIOS would prevent correct operation even if the driver builds.

Study notes:
- The help text is unusually substantive and documents real deployment prerequisites, especially BAR aperture and partition activation expectations.

## `sources/bpf-next/drivers/ntb/hw/idt/Makefile`
Build rule for the IDT NTB backend.

Important symbols/configuration:
- `obj-$(CONFIG_NTB_IDT) += ntb_hw_idt.o`

Dependencies/integration:
- Ties the IDT backend to its config symbol.

Risks:
- None.

Study notes:
- Only the build hook is visible here; implementation is outside this work item.
