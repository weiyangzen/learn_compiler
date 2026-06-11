# Research: sources/bpf-next/drivers/nfc/s3fwrn5/phy_common.h

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/s3fwrn5/phy_common.h`
Purpose: Shared transport-side state and helper prototypes for S3FWRN5 physical layers.

Important symbols/configuration: `struct phy_common` holds `nci_dev`, GPIOs, a mutex, and current mode; exposes wake/mode/power helpers.

Dependencies/integration: central header for I2C and UART PHY implementations and shared mode semantics.

Risks/study notes: transport code depends on this mutex for both power-state and RX/TX ordering, so misuse can introduce subtle mode races.
