# Research: sources/bpf-next/drivers/bluetooth/btintel.c

Source group: `group-001072-834cdd0698b2`
Grouped report: `Docs/researches/groups/group-001072-834cdd0698b2_research.md`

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
