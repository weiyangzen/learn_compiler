## `sources/bpf-next/drivers/bluetooth/hci_bcm.c`
- Purpose: Broadcom UART HCI transport driver covering classic tty/ldisc and `serdev` attachment, plus platform power/resource management for ACPI/DT-described chips.
- Important symbols: `struct bcm_device` holds platform resources and policy knobs; `struct bcm_data` is per-open transport state; `bcm_proto` registers the HCI UART protocol; `bcm_set_baudrate()` issues Broadcom VSCs `0xfc45` and `0xfc18`; `bcm_setup()` sequences `btbcm_initialize()` / optional firmware load / PCM params / `btbcm_finalize()`.
- Configuration and match data: ACPI IDs in `bcm_acpi_match`, OF compatibles in `bcm_bluetooth_of_match`, per-chip quirks via `struct bcm_device_data` (`no_early_set_baudrate`, `drive_rts_on_open`, `no_uart_clock_set`, `max_autobaud_speed`, `max_speed`), and module param `irq_polarity`.
- Dependencies: Linux GPIO/clk/regulator/PM/ACPI/OF/serdev/platform APIs, Bluetooth core/HCI UART layer, and Broadcom helpers from `btbcm.h`.
- Integration role: Bridges board resources to the generic UART transport; powers hardware, manages runtime PM wake IRQs, configures controller baudrate and sleep mode, and hands H4-framed traffic to `h4_recv_buf()`.
- Risks: Heavy state coupling between global `bcm_device_list`, open/close paths, and PM callbacks; error unwinding in `bcm_gpio_set_power()` is nontrivial; behavior depends on firmware/ACPI quirks and platform-specific GPIO ordering; IRQ/runtime-PM is silently disabled on known-bad DMI systems.
- Study notes: Read this alongside `hci_ldisc.c` for protocol lifecycle, `hci_h4.c` for receive framing, and `btbcm` helpers for firmware/PCM/address handling. Pay attention to the two probe models: `platform_driver` for resource ownership and `serdev_device_driver` for direct UART devices.

## `sources/bpf-next/drivers/bluetooth/hci_bcm4377.c`
- Purpose: PCIe HCI driver for Broadcom 4377/4378/4387/4388 that talks to firmware via DMA-backed “Converged IPC” rings instead of UART.
- Important symbols: `struct bcm4377_context`, `struct bcm4377_ring_state`, `struct bcm4377_transfer_ring`, and `struct bcm4377_completion_ring` describe the ABI shared with firmware; `bcm4377_enqueue()` posts ring entries; `bcm4377_irq()` consumes completion rings and boot/RTI state changes; `bcm4377_boot()` loads `.bin`; `bcm4377_setup_rti()` publishes the shared-memory context; `bcm4377_hci_open/close/setup/send_frame()` expose the device to Bluetooth core.
- Configuration and match data: `bcm4377_hw_variants[]` encodes per-chip MMIO window layout, OTP offset, errata quirks, ASPM handling, and calibration/PTB upload callbacks; DMI/OF provide `board_type`; firmware naming derives from chip ID, OTP `stepping`, OTP `vendor`, and board type.
- Dependencies: PCI/MSI/DMA APIs, firmware loading, DMI/OF, Bluetooth core, and synchronous HCI commands for calibration/PTB/BDADDR operations.
- Integration role: Initializes PCI config windows, parses OTP to identify board/vendor/stepping, boots firmware, establishes RTI/control rings, then creates HCI/ACL/SCO tx/rx rings used directly by `hci_dev`.
- Risks: ABI is reverse-engineered and partially “hardcoded in firmware”; many fields are marked unknown and assumptions are encoded as constants. Ring handling is concurrency-sensitive, uses generation-tagged message IDs, and can fail badly on stale/invalid completions. A wrong firmware blob, board type, or DMA window assumption will block boot.
- Study notes: The control path is split into three phases: PCI/window setup, firmware boot/RTI bring-up, then ring creation on `hci_open()`. The event/ack separation and “virtual” vs mapped D2H rings are the key design concepts to trace first.

## `sources/bpf-next/drivers/bluetooth/hci_bcsp.c`
- Purpose: Implements the legacy BCSP three-wire UART transport with reliable/unreliable channels, SLIP escaping, CRC option, ACK windowing, and minimal link-establishment handling.
- Important symbols: `struct bcsp_struct` stores tx queues, retransmission timer, sequencing, and receive parser state; `bcsp_prepare_pkt()` builds framed packets; `bcsp_dequeue()` enforces `BCSP_TXWINSIZE`; `bcsp_pkt_cull()` retires acked reliable packets; `bcsp_recv()` is the bytewise state machine; `bcsp_timed_event()` retransmits on timeout.
- Configuration: module params `txcrc` and `hciextn`; packet/channel constants `BCSP_ACK_PKT`, `BCSP_LE_PKT`, BCSP header semantics, and custom CRC nibble-table logic.
- Dependencies: Generic HCI UART core plus sk_buff/timer utilities; no board-resource management.
- Integration role: Registered as protocol `HCI_UART_BCSP`; converts HCI ACL/CMD/SCO traffic into BCSP reliable/unreliable channels and translates received BCSP traffic back into HCI frames or vendor-extension events.
- Risks: Parser is hand-rolled and byte-oriented, so malformed escape sequences, checksum failures, and out-of-order packets are frequent failure paths. Reliability logic relies on small modulo-8 sequence arithmetic and timer-driven retransmission.
- Study notes: Distinguish three packet classes: reliable HCI ACL/CMD, unreliable SCO, and link-establishment packets on channel 1. The `hciextn` path repacks unknown BCSP channels as vendor HCI events.

## `sources/bpf-next/drivers/bluetooth/hci_h4.c`
- Purpose: Minimal H4 UART transport plus the shared `h4_recv_buf()` frame reassembly helper used by multiple Bluetooth UART drivers.
- Important symbols: `struct h4_struct` with `rx_skb` and `txq`; `h4_enqueue()` prepends the packet type byte; `h4_recv()` delegates to `h4_recv_buf()`; `h4_recv_pkts[]` defines ACL/SCO/EVENT/ISO frame formats.
- Dependencies: HCI UART core and Bluetooth receive callbacks such as `hci_recv_frame()`.
- Integration role: Baseline HCI UART protocol `HCI_UART_H4`. More importantly, `h4_recv_buf()` is exported and reused by Broadcom, Intel, TI HCILL, Marvell, and any transport that still consumes H4-style framing with custom extra packet types.
- Risks: `h4_recv_buf()` is generic but subtle: it tracks expected header/data lengths, tailroom checks, and post-frame alignment padding. Bad packet tables or wrong `alignment`/`padding` settings can misframe subsequent packets.
- Study notes: The reusable parser is the main artifact here. Understand `struct h4_recv_pkt` fields (`type`, `hlen`, `loff`, `lsize`, `maxlen`) since many other drivers extend H4 by adding custom packet types to this machinery.

## `sources/bpf-next/drivers/bluetooth/hci_h5.c`
- Purpose: H5/Three-wire UART transport with SLIP framing, reliable windowing, link initialization, sleep/wakeup signaling, and vendor hooks for serdev-attached devices, notably Realtek.
- Important symbols: `struct h5` tracks protocol state, sleep state, tx/rx sequencing, retransmission timer, and optional vendor data; `h5_handle_internal_rx()` implements H5 sync/config/sleep/wakeup packets; `h5_prepare_pkt()` encodes outbound frames; `h5_recv()` and its staged helpers parse inbound frames; `h5_serdev_probe()` wires vendor-specific support.
- Configuration and vendor layer: `struct h5_vnd` supplies `setup/open/close/suspend/resume` hooks plus ACPI GPIO mapping and private data sizing; `h5_device_data` enables flags like `H5_INFO_WAKEUP_DISABLE`; OF/ACPI tables currently target Realtek parts.
- Dependencies: HCI UART core, serdev/runtime PM, GPIOs, ACPI/OF, CRC-CCITT, and optional Realtek support from `btrtl.h`.
- Integration role: Provides generic H5 transport while allowing vendor-specific bootstrap. The Realtek path resets the controller, adjusts UART settings, downloads firmware, and changes runtime-PM behavior before the HCI core starts normal traffic.
- Risks: State machine correctness is critical: initialization states (`UNINITIALIZED/INITIALIZED/ACTIVE`) and sleep states (`AWAKE/SLEEPING/WAKING_UP`) interact with retransmission and wakeup packets. `h5_reset_rx()` clears `H5_CRC`, so parser-state transitions deserve careful scrutiny when debugging mixed CRC/no-CRC links.
- Study notes: Split analysis into three layers: pure H5 transport, serdev/vendor binding, and Realtek-specific lifecycle. The timer is used both for link bring-up retries and reliable-packet retransmission.

## `sources/bpf-next/drivers/bluetooth/hci_intel.c`
- Purpose: Intel UART HCI transport with bootloader/firmware download support, baudrate switching, and Intel-specific low-power mode over extra H4 packet types plus platform GPIO/IRQ integration.
- Important symbols: `struct intel_data` stores transport state bits and LPM work/queues; `struct intel_device` represents the companion platform device with reset GPIO and host-wake IRQ; `intel_setup()` is the main bootloader/firmware/DDC sequence; `intel_set_baudrate()` uses Intel VSCs; `intel_recv_event()` intercepts bootloader notifications; `intel_recv_lpm()` handles custom LPM packets.
- Configuration: state bits cover bootloader/download/boot/LPM/suspend transitions; ACPI match table identifies companion platform devices; ACPI GPIO mapping names `reset` and `host-wake`.
- Dependencies: HCI UART core, Intel Bluetooth helpers from `btintel.h`, firmware loading, ACPI/platform GPIO/IRQ/runtime PM.
- Integration role: Pairs a tty-attached HCI UART with a separate platform device that owns reset/wake resources. The driver powers the controller, downloads `.sfi` firmware and `.ddc` config, injects a synthetic command complete for the Intel reset opcode, and exposes LPM via extra H4 packet parsing.
- Risks: Multiple asynchronous mechanisms interact: bootloader events, runtime-PM suspend/resume, host-wake IRQs, and queued LPM control packets. The `intel_device_list` parent-device matching is implicit and platform-dependent. Failure handling often continues after timeouts, so the effective state may be ambiguous during recovery.
- Study notes: The code makes more sense if read as two halves: firmware/bootstrap (`intel_setup`) and runtime power management (`intel_lpm_*`, IRQ, PM callbacks). `intel_recv_pkts[]` shows how Intel extends H4 with the `HCI_LPM_PKT` channel.

## `sources/bpf-next/drivers/bluetooth/hci_ldisc.c`
- Purpose: Core HCI UART framework and tty line discipline glue. It registers per-protocol backends, owns `struct hci_uart`, bridges tty I/O to Bluetooth core, and initializes protocol modules at driver load.
- Important symbols: global `hup[]` protocol table; `hci_uart_register_proto()` / `_unregister_proto()`; `hci_uart_tx_wakeup()` and `hci_uart_write_work()` for serialized transmit; `hci_uart_register_dev()` and `hci_uart_set_proto()` for HCI device creation; `hci_uart_tty_*` line-discipline callbacks; `hci_uart_setup()` for generic speed setup and optional vendor autodetect.
- Configuration: supports protocol flags like `HCI_UART_RAW_DEVICE`, `HCI_UART_RESET_ON_INIT`, `HCI_UART_INIT_PENDING`, `HCI_UART_EXT_CONFIG`, `HCI_UART_VND_DETECT`; conditionally calls `*_init()` / `*_deinit()` for compiled-in protocol modules.
- Dependencies: tty line discipline API, HCI core, serdev-aware helpers in `struct hci_uart`, and vendor helpers `btintel`/`btbcm` for autodetection.
- Integration role: This is the hub every UART protocol plugs into. It manages protocol lifetime, locking (`proto_lock`), tx buffering, tty callbacks, HCI registration, and ioctl-based protocol selection for classic tty deployments.
- Risks: Concurrency is central: transmit work, tty close, protocol init, and receive callbacks all synchronize through flags and `proto_lock`. Incorrect flag transitions can expose use-after-close or missed wakeups. Protocols depend on the exact `PROTO_INIT`/`PROTO_READY` contract.
- Study notes: Start here to understand the common lifecycle, then read individual protocol files as pluggable `struct hci_uart_proto` implementations. `hci_uart_set_flow_control()` also explains tty-vs-serdev behavioral differences used elsewhere.

## `sources/bpf-next/drivers/bluetooth/hci_ll.c`
- Purpose: Texas Instruments HCILL transport, which layers TI low-power signaling on top of H4, plus optional serdev-based TI firmware download and board provisioning.
- Important symbols: `struct ll_struct` keeps HCILL state and wait queues; `send_hcill_cmd()` emits 1-byte HCILL control packets; `ll_enqueue()` diverts outbound traffic depending on sleep state; `ll_device_want_to_*` and `ll_device_woke_up()` implement the HCILL state machine; `ll_recv()` uses `h4_recv_buf()` with HCILL packet types; `ll_setup()` handles firmware, BDADDR, and baudrate for serdev devices.
- Configuration and match data: HCILL command bytes and `hcill_states_e`; OF match table for TI chips/modules; optional quirks like `broken_enhanced_setup`; NVMEM `bd-address` support.
- Dependencies: HCI UART core, serdev, TI firmware script parsing types from `ti_wilink_st.h`, optional GPIO/clock/NVMEM/OF facilities.
- Integration role: For basic transport it is an H4 extension with sleep/wake packets; for serdev it additionally resets the chip, downloads `.bts` firmware scripts, sets BDADDR, and optionally switches to operational baudrate via a TI vendor command.
- Risks: The HCILL power-state machine is lock-sensitive and packets can be stranded in `tx_wait_q` if transitions misfire. Firmware download logic interprets a binary script format inline and only handles selected action types.
- Study notes: Separate the pure protocol half from the TI serdev/bootstrap half. The receive path is simple because HCILL control bytes are treated as zero-length H4 packet types layered into the generic H4 parser.

## `sources/bpf-next/drivers/bluetooth/hci_mrvl.c`
- Purpose: Marvell UART/serdev HCI transport with a firmware-download handshake driven by controller “chip version” and “firmware request” packets before normal HCI traffic begins.
- Important symbols: `struct mrvl_data` stores H4 receive state, normal/raw tx queues, firmware flags, and requested fragment length; `mrvl_recv_chip_ver()` and `mrvl_recv_fw_req()` parse custom control packets; `mrvl_load_firmware()` waits for controller-driven chunk requests and feeds raw firmware bytes; `mrvl_setup()` handles helper firmware, baudrate switch, and final firmware; `mrvl_set_baudrate()` supports newer parts where Wi-Fi may preload BT firmware.
- Configuration and match data: OF match table selects `mrvl_proto_8897` vs `mrvl_proto_8997`; custom packet constants `HCI_FW_REQ_PKT`, `HCI_CHIP_VER_PKT`, `MRVL_ACK/NAK/RAW_DATA`, and vendor baudrate opcode `0xFC09`.
- Dependencies: HCI UART core, serdev/OF, firmware loading, and the generic H4 parser extended with Marvell-specific packet types.
- Integration role: Sits between HCI UART and Marvell bootstrap protocol. It blocks or drops received noise until firmware is loaded, services controller chunk requests, and only then transitions into ordinary H4 HCI operation.
- Risks: Firmware transfer is controller-paced and timeout-driven; if request sizes are wrong or the controller stops requesting, loading stalls. State bits gate receive behavior, so misordered events can drop real traffic. The 8997 baudrate path depends on CTS signaling and external Wi-Fi-managed firmware state.
- Study notes: The unusual piece is the `rawq` path: firmware bytes are sent as raw transport data, not HCI packets. Compare `mrvl_proto_8897` and `_8997` to see where bootstrap is firmware-helper-based versus VSC baudrate-based.
