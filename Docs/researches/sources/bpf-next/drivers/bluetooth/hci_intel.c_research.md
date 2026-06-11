# Research: sources/bpf-next/drivers/bluetooth/hci_intel.c

Source group: `group-001075-ce328674e59c`
Grouped report: `Docs/researches/groups/group-001075-ce328674e59c_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_intel.c`
- Purpose: Intel UART HCI transport with bootloader/firmware download support, baudrate switching, and Intel-specific low-power mode over extra H4 packet types plus platform GPIO/IRQ integration.
- Important symbols: `struct intel_data` stores transport state bits and LPM work/queues; `struct intel_device` represents the companion platform device with reset GPIO and host-wake IRQ; `intel_setup()` is the main bootloader/firmware/DDC sequence; `intel_set_baudrate()` uses Intel VSCs; `intel_recv_event()` intercepts bootloader notifications; `intel_recv_lpm()` handles custom LPM packets.
- Configuration: state bits cover bootloader/download/boot/LPM/suspend transitions; ACPI match table identifies companion platform devices; ACPI GPIO mapping names `reset` and `host-wake`.
- Dependencies: HCI UART core, Intel Bluetooth helpers from `btintel.h`, firmware loading, ACPI/platform GPIO/IRQ/runtime PM.
- Integration role: Pairs a tty-attached HCI UART with a separate platform device that owns reset/wake resources. The driver powers the controller, downloads `.sfi` firmware and `.ddc` config, injects a synthetic command complete for the Intel reset opcode, and exposes LPM via extra H4 packet parsing.
- Risks: Multiple asynchronous mechanisms interact: bootloader events, runtime-PM suspend/resume, host-wake IRQs, and queued LPM control packets. The `intel_device_list` parent-device matching is implicit and platform-dependent. Failure handling often continues after timeouts, so the effective state may be ambiguous during recovery.
- Study notes: The code makes more sense if read as two halves: firmware/bootstrap (`intel_setup`) and runtime power management (`intel_lpm_*`, IRQ, PM callbacks). `intel_recv_pkts[]` shows how Intel extends H4 with the `HCI_LPM_PKT` channel.
