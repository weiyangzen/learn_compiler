# Research: sources/bpf-next/drivers/net/ethernet/google/Kconfig

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/Kconfig`
Purpose: build-time configuration entry point for Google Ethernet drivers.

Important symbols/configuration:
- `config NET_VENDOR_GOOGLE`: vendor menu gate, default `y`.
- `config GVE`:
  - `tristate`
  - depends on `PCI_MSI && (X86 || CPU_LITTLE_ENDIAN)`
  - depends on `PTP_1588_CLOCK_OPTIONAL`
  - selects `PAGE_POOL`

Dependencies:
- Kernel Kconfig symbols for MSI, endianness/arch, and optional PTP clock support.

Integration role:
- Enables the `gve/` subtree and ensures basic architectural/runtime prerequisites for the driver.

Risks:
- The explicit `CPU_LITTLE_ENDIAN`/`X86` dependency signals endianness sensitivity in the implementation or device ABI.
- `PAGE_POOL` is selected automatically, so RX paths likely assume page_pool availability.

Study notes:
- Read with `gve.h` to connect config choices to timestamping and page-pool-backed RX.
