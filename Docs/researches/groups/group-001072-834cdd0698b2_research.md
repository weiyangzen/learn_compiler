## `sources/bpf-next/drivers/bluetooth/btintel.c`
Purpose: core Intel Bluetooth support layer shared by transports. It handles controller identification, firmware/DDC download, boot/reset orchestration, diagnostics, ACPI/EFI tuning, devcoredump hookup, Intel vendor HCI event handling, and optional regmap-backed register access.

Important symbols/configuration:
- Firmware/version paths split into legacy `struct intel_version` flow and TLV `struct intel_version_tlv` flow.
- Firmware download pipeline centers on `btintel_secure_send()`, `btintel_download_firmware_payload()`, `btintel_download_firmware()`, `btintel_download_fw_tlv()`, `btintel_boot()`, and `btintel_bootloader_setup_tlv()`.
- Boot/download state is synchronized through `btintel_data.flags` via helpers/macros from `btintel.h`: `INTEL_BOOTLOADER`, `INTEL_DOWNLOADING`, `INTEL_BOOTING`, `INTEL_WAIT_FOR_D0`, `INTEL_FIRMWARE_FAILED`.
- Security header constants drive firmware parsing: RSA/ECDSA/hybrid offsets and sizes (`RSA_HEADER_LEN`, `ECDSA_OFFSET`, `BTINTEL_CMD_BUFFER_OFFSET`, header version constants).
- Platform policy hooks include ACPI DSM/`_PRR` reset handling, PPAG (`btintel_set_ppag()`), SAR (`btintel_set_specific_absorption_rate()`), and EFI DSBR (`btintel_set_dsbr()`).

Dependencies:
- Linux firmware loader, ACPI, EFI, regmap, kernel wait-bit APIs, and Bluetooth HCI core sync command helpers (`__hci_cmd_sync`, `__hci_cmd_sync_ev`, `hci_recv_frame`, quirk setters, devcoredump registration).
- Heavily depends on type/layout definitions and macros from `btintel.h`.

Integration role:
- `btintel_configure_setup()` installs Intel callbacks into an `hci_dev`.
- `btintel_setup_combined()` is the main setup state machine for USB/UART-like transports: version read, quirk setup, legacy vs TLV branching, firmware/DDC loading, optional debug/coredump enablement, and event-mask setup.
- `btintel_recv_event()` demultiplexes Intel vendor events for boot completion, secure-send completion, and telemetry/diagnostic exception handling.

Risks:
- Firmware parsing trusts embedded command/event structure; many corruption checks exist, but malformed firmware still drives complex pointer arithmetic and variant-specific offsets.
- Several paths intentionally ignore helper failures after logging (`btintel_set_event_mask`, DDC load, PPAG/SAR), so setup can succeed with degraded behavior.
- Global `coredump_info` is static and shared, so concurrent devices would overwrite metadata.
- PCI-specific D0 signaling is partly coupled here (`INTEL_WAIT_FOR_D0`) and partly in the transport, so state sequencing is easy to regress.

Study notes:
- Read in layers: version parsing, secure firmware send, boot/wait flag protocol, then policy extras (DDC/PPAG/SAR/DSBR).
- The code supports three eras: legacy ROM patching (`*.bseq`), legacy bootloader SFI, and newer TLV/IML flows.
- `btintel_download_wait()` and `btintel_boot_wait*()` are the rendezvous points with asynchronous vendor events.

## `sources/bpf-next/drivers/bluetooth/btintel.h`
Purpose: shared Intel Bluetooth ABI/header for transport drivers. It defines firmware/version structures, TLV IDs, CNVi/CNVr decoding helpers, device flags, SAR/DDC command payloads, and public APIs/stubs.

Important symbols/configuration:
- TLV namespace (`INTEL_TLV_*`) and extraction macros like `INTEL_HW_PLATFORM`, `INTEL_HW_VARIANT`, `INTEL_CNVX_TOP_TYPE/STEP/PACK_SWAB`.
- On-wire structs are packed and effectively ABI-critical: `intel_version`, `intel_version_tlv`, `intel_boot_params`, `intel_bootup`, `intel_secure_send_result`, `intel_reset`, `intel_offload_use_cases`, `btintel_cp_ddc_write`, `btintel_sar_inc_pwr`.
- Runtime state lives in `struct btintel_data` with bitmap flags and optional `acpi_reset_method`.
- Build gating is via `CONFIG_BT_INTEL` or `CONFIG_BT_INTEL_PCIE`; otherwise inline stubs return `-EOPNOTSUPP`/`-ENODEV`.

Dependencies:
- Bluetooth core types (`struct hci_dev`, `bdaddr_t`, `struct sk_buff`), regmap, bitmap/wait-bit infrastructure.

Integration role:
- Used by both generic Intel support and the PCIe transport.
- Encodes the handshake contract between transport IRQ/event code and common setup code via flag helpers and exported function prototypes.

Risks:
- Stub prototypes are not fully signature-matched in every case; callers must be compiled only through the intended config paths.
- Many structures map directly to firmware responses; any packing or field-order drift would break runtime interoperability.

Study notes:
- This file is the quickest map of Intel feature areas: boot/reset, TLV firmware identity, telemetry, PPAG/SAR, and transport synchronization flags.
- The flag macros explain how `btintel.c` blocks on asynchronous firmware events without explicit completions.

## `sources/bpf-next/drivers/bluetooth/btintel_pcie.c`
Purpose: Intel Bluetooth PCIe transport driver. It owns PCIe device discovery, BAR/DMA/MSI-X setup, TX/RX ring management, boot-stage/alive-interrupt handling, transport-specific event framing, error recovery, PM D0/D3 transitions, and PCIe-specific coredump/trace extraction.

Important symbols/configuration:
- PCI ID table `btintel_pcie_table` limits support to a small set of recent Intel parts.
- TX/RX path uses shared-memory rings: `tfd`, `urbd0`, `frbd`, `urbd1`, `rfh_hdr`, plus IA arrays in `struct btintel_pcie_data`.
- Boot/alive state machine is encoded by `alive_intr_ctxt` values (`BTINTEL_PCIE_ROM`, `...FW_DL`, `...INTEL_HCI_RESET1/2`, `...D0`, `...D3`) and processed in `btintel_pcie_msix_gp0_handler()`.
- Setup path is `probe -> config_pcie -> alloc -> enable_bt -> start_rx -> setup_hdev`; HCI setup later calls `btintel_pcie_setup()`/`btintel_pcie_setup_internal()`, which hand off firmware logic to common Intel TLV code.
- Error handling/recovery centers on `btintel_pcie_dump_debug_registers()`, `btintel_pcie_read_hwexp()`, `btintel_pcie_dump_traces()`, `btintel_pcie_reset_bt()`, async `btintel_pcie_reset()`, and per-BDF retry tracking in `btintel_pcie_dev_recovery`.
- PM transitions use `btintel_pcie_set_dxstate()` and boot-stage polling via GP0 interrupts; hibernate/freeze force reset-and-redownload behavior on resume.

Dependencies:
- PCI, DMA pool/coherent allocation, MSI-X, workqueues, wait queues, devcoredump, and common Intel helpers from `btintel.c`/`btintel.h`.
- Register layout and DMA descriptor definitions come from `btintel_pcie.h`.

Integration role:
- Exposes an `hci_dev` with PCI transport semantics: custom `send`, `setup`, `reset`, `hw_error`, `wakeup`, and HCI driver command support.
- Reuses common Intel firmware/version/download/event logic but overrides event handling where PCIe requires D0 transition and 4-byte packet typing.

Risks:
- Ring and completion code is timing-sensitive; IA pointer corruption or missed interrupts would stall TX/RX.
- `btintel_pcie_send_sync()` mutates alive context and waits on both TX completion and GP0 interrupts; mismatch between firmware behavior and expected context transitions can deadlock setup/reset.
- Recovery is intentionally invasive: unregister/re-register HCI device and reset PCI function asynchronously. That reduces brick risk but increases statefulness and race surface.
- There is duplicated `#define BTINTEL_PCIE_MAGIC_NUM`, harmless but sloppy.
- Many debug/coredump paths assume device memory format and sizes based on CNVi family IDs; wrong family mapping would produce invalid dumps.

Study notes:
- Best reading order: descriptor/DMA allocation, MSI-X handlers, send/recv framing, `enable_bt()`, then `setup_internal()`.
- The common Intel boot code relies on PCIe transport to clear `INTEL_WAIT_FOR_D0`; that handoff happens in `btintel_pcie_recv_event()` and GP0 handling.
- Transport packet type is 4 bytes, not 1 byte like normal HCI transports; that distinction explains most send/recv special casing.

## `sources/bpf-next/drivers/bluetooth/btintel_pcie.h`
Purpose: transport-private register map, descriptor layouts, constants, and device state container for Intel Bluetooth PCIe.

Important symbols/configuration:
- CSR register offsets define the hardware programming model: function control, boot stage, sleep control, CI address, mailbox, peripheral memory access, and MSI-X registers.
- Boot-stage bits (`BTINTEL_PCIE_CSR_BOOT_STAGE_*`) and interrupt cause enums are central to setup, PM, and recovery logic.
- Queue sizing is fixed here: `BTINTEL_PCIE_TX_DESCS_COUNT=32`, `BTINTEL_PCIE_RX_DESCS_COUNT=64`, `BTINTEL_PCIE_BUFFER_SIZE=4096`, single MSI-X vector.
- `struct ctx_info` is the firmware-facing DMA context block; `tfd`, `urbd0`, `frbd`, `urbd1`, `rfh_hdr`, `ia`, `txq`, `rxq`, `btintel_pcie_dbgc`, and `btintel_pcie_dump_header` define the transport ABI and in-memory driver layout.
- Inline MMIO helpers (`btintel_pcie_rd_reg32`, `wr_reg32`, `set/clr_reg_bits`, `rd_dev_mem`) are the only register access layer.

Dependencies:
- PCI DMA primitives, Bluetooth HCI types, Linux bit macros, and endianness/packing assumptions.

Integration role:
- Included only by the PCIe transport implementation; it codifies the firmware/driver shared memory contract and debug buffer format.

Risks:
- These structs are hardware ABI. Any padding/alignment mistake would corrupt ring or CI interpretation.
- Several bitfield structs (`ctx_info`, `urbd0`, `urbd1`, `rfh_hdr`) are compiler-layout-sensitive; the code assumes kernel toolchains and packing semantics remain compatible.

Study notes:
- This header is the authoritative reference for the PCIe firmware interface.
- Understanding `ctx_info` plus the queue descriptor structs makes the C implementation much easier to follow.

## `sources/bpf-next/drivers/bluetooth/btmrvl_debugfs.c`
Purpose: debugfs control/status surface for the Marvell Bluetooth driver.

Important symbols/configuration:
- `struct btmrvl_debugfs_data` stores `config` and `status` directory dentries.
- Writable control files trigger command preparation through shared driver state: `pscmd`, `hscmd`, `hscfgcmd`.
- Read-only/live config exports include `psmode`, `gpiogap`, `hsmode`, and status values from `priv->adapter` / `priv->btmrvl_dev`.

Dependencies:
- debugfs, `btmrvl_drv.h`, and the Marvell main thread/command machinery (`btmrvl_prepare_command`, `main_thread.wait_q`).

Integration role:
- `btmrvl_debugfs_init()` is called after HCI registration in `btmrvl_main.c`; writes only stage state and wake the main service thread, which later sends the real vendor commands.
- `btmrvl_debugfs_remove()` tears down the subtree during card removal.

Risks:
- Debugfs writes directly mutate driver state without additional validation beyond integer parsing.
- No synchronization beyond existing driver thread model; concurrent writes could reorder command intentions.

Study notes:
- This file is thin glue, but it shows the user-facing toggles the Marvell driver expects: power-save mode, host-sleep enable, and host-sleep config.

## `sources/bpf-next/drivers/bluetooth/btmrvl_drv.h`
Purpose: shared definitions for the Marvell Bluetooth driver family, including device/adapter/private state, vendor command/event IDs, and exported helper prototypes.

Important symbols/configuration:
- Transport framing limits: `BTM_HEADER_LEN`, `BTM_UPLD_SIZE`.
- State enums/constants for PS/HS flows (`BT_PS_*`, `HS_*`, `PS_*`) and wait timeouts.
- Core structs:
  - `btmrvl_device` holds controller-facing configuration/flags.
  - `btmrvl_adapter` holds runtime queues, PS/HS state, wait queues, and suspend state.
  - `btmrvl_private` binds everything with transport callbacks and driver lock.
- Vendor command/event opcodes define the firmware protocol used by `btmrvl_main.c`.

Dependencies:
- kthread, skbuff, interrupt/IO/platform/PM headers, Bluetooth core types.

Integration role:
- Shared contract between `btmrvl_main.c`, `btmrvl_debugfs.c`, and transport-specific code such as SDIO.
- Function pointers in `btmrvl_private` let the core logic stay transport-agnostic for send/wakeup/interrupt processing.

Risks:
- Driver behavior is heavily stateful; many booleans and small integers encode protocol state, so ordering bugs are plausible.
- This header exposes raw firmware protocol constants with little abstraction, making misuse easy in transport code.

Study notes:
- Read this before `btmrvl_main.c`; it defines almost every state machine variable seen there.
- `sendcmdflag`, `cmd_complete`, `ps_state`, and `hs_state` are the key handshake fields.

## `sources/bpf-next/drivers/bluetooth/btmrvl_main.c`
Purpose: common Marvell Bluetooth driver logic above the transport layer. It manages the service thread, vendor command/event protocol, HCI device registration, power-save/host-sleep flows, device-tree calibration/config, and TX framing.

Important symbols/configuration:
- Event/interrupt processing:
  - `btmrvl_interrupt()` marks wake state and wakes the main thread.
  - `btmrvl_check_evtpkt()` intercepts `HCI_EV_CMD_COMPLETE` to satisfy synchronous vendor command waits and optionally suppress Marvell vendor responses.
  - `btmrvl_process_event()` consumes Marvell vendor events and updates PS/HS/module state.
- Synchronous command path is `btmrvl_send_sync_cmd()`, using the shared TX queue plus `cmd_wait_q`.
- Setup/config path is `btmrvl_setup()`: module bring-up, DT-based GPIO/gap/calibration load, SCO-to-host routing, pscan reporting, PS enable, and HS config.
- Main service loop `btmrvl_service_main_thread()` arbitrates interrupts, wakeups from PS sleep, and queued TX packets.
- HCI integration is installed in `btmrvl_register_hdev()` with custom `send`, `setup`, `set_bdaddr`, and `wakeup`.

Dependencies:
- Bluetooth HCI core, kernel thread/waitqueue APIs, DT property readers, and SDIO card definitions from `btmrvl_sdio.h`.
- Transport callbacks supplied through `btmrvl_private`.

Integration role:
- Serves as the reusable Marvell core for SDIO-based transport code.
- TX packets are repackaged with a 4-byte Marvell transport header in `btmrvl_tx_pkt()` before calling the transport `hw_host_to_card()` callback.

Risks:
- `btmrvl_enable_ps()` logs errors but always returns `0`, which can hide setup failures.
- The main thread and synchronous command path share the same TX queue and flags; races are controlled informally through state flags and waits.
- Event filtering in `btmrvl_check_evtpkt()` drops vendor command-complete packets after wakeup, so protocol assumptions are tight.
- DT calibration loading assumes a fixed `BT_CAL_DATA_SIZE` payload.

Study notes:
- The architectural center is the service thread, not IRQ context.
- Marvell vendor commands are sent as HCI packets with `MRVL_VENDOR_PKT` type, then wrapped again by the Marvell transport header before reaching hardware.
- PS/HS behavior is split across interrupt updates, vendor event handling, and queued command issuance; follow those three together.
