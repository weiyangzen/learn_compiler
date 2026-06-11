# Research: sources/bpf-next/include/linux/mmc/sdio_func.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmc/sdio_func.h`
- Purpose: SDIO function-device object model, driver registration API, and function-level IO helpers.
- Important symbols/config:
  - `struct sdio_func_tuple` stores unknown CIS tuples as a linked list with flexible payload.
  - `struct sdio_func` is the per-function device: parent card, `struct device`, IRQ handler, function number, IDs/class, block sizes, enable timeout, DMA scratch buffer, rev/info strings, tuple list, and presence state.
  - `struct sdio_driver` is the function-driver registration object with `probe/remove/shutdown`.
  - Match/registration helpers: `SDIO_DEVICE`, `SDIO_DEVICE_CLASS`, `sdio_register_driver`, `module_sdio_driver`.
  - API surface includes host claim/release, function enable/disable, block-size setup, IRQ claim/release, register and FIFO IO, F0 access, PM flag management, and retune control.
- Dependencies/integration:
  - Integrates SDIO functions with the Linux device model and module auto-binding.
  - Function drivers sit above MMC core/card objects but below subsystem clients like WLAN/BT drivers.
- Risks:
  - Most APIs require correct host claiming discipline; misuse can race ongoing bus traffic.
  - `tmpbuf` implies DMAability requirements for some transfer paths.
  - F0 access has special restrictions relative to ordinary function-space access.
- Study notes:
  - This is the main external driver-facing SDIO header; if studying subsystem layering, start here after `sdio.h`.
