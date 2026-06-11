# Research: sources/bpf-next/drivers/bluetooth/hci_h5.c

Source group: `group-001075-ce328674e59c`
Grouped report: `Docs/researches/groups/group-001075-ce328674e59c_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_h5.c`
- Purpose: H5/Three-wire UART transport with SLIP framing, reliable windowing, link initialization, sleep/wakeup signaling, and vendor hooks for serdev-attached devices, notably Realtek.
- Important symbols: `struct h5` tracks protocol state, sleep state, tx/rx sequencing, retransmission timer, and optional vendor data; `h5_handle_internal_rx()` implements H5 sync/config/sleep/wakeup packets; `h5_prepare_pkt()` encodes outbound frames; `h5_recv()` and its staged helpers parse inbound frames; `h5_serdev_probe()` wires vendor-specific support.
- Configuration and vendor layer: `struct h5_vnd` supplies `setup/open/close/suspend/resume` hooks plus ACPI GPIO mapping and private data sizing; `h5_device_data` enables flags like `H5_INFO_WAKEUP_DISABLE`; OF/ACPI tables currently target Realtek parts.
- Dependencies: HCI UART core, serdev/runtime PM, GPIOs, ACPI/OF, CRC-CCITT, and optional Realtek support from `btrtl.h`.
- Integration role: Provides generic H5 transport while allowing vendor-specific bootstrap. The Realtek path resets the controller, adjusts UART settings, downloads firmware, and changes runtime-PM behavior before the HCI core starts normal traffic.
- Risks: State machine correctness is critical: initialization states (`UNINITIALIZED/INITIALIZED/ACTIVE`) and sleep states (`AWAKE/SLEEPING/WAKING_UP`) interact with retransmission and wakeup packets. `h5_reset_rx()` clears `H5_CRC`, so parser-state transitions deserve careful scrutiny when debugging mixed CRC/no-CRC links.
- Study notes: Split analysis into three layers: pure H5 transport, serdev/vendor binding, and Realtek-specific lifecycle. The timer is used both for link bring-up retries and reliable-packet retransmission.
