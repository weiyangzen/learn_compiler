# Research: sources/bpf-next/drivers/usb/serial/visor.c

Source group: `group-003457-fc869dd70d99`
Grouped report: `Docs/researches/groups/group-003457-fc869dd70d99_research.md`

## `sources/bpf-next/drivers/usb/serial/visor.c`
- Purpose: driver family for Handspring Visor, Palm OS, and Sony Clie USB devices, including multiple device variants that need different port-count and endpoint-layout handling.
- Important symbols: three `usb_serial_driver` instances (`handspring_device`, `clie_5_device`, `clie_3_5_device`); `visor_probe()` dispatches to Palm OS 3 vs 4 startup handlers via `id->driver_info`; `visor_calc_num_ports()` and `clie_5_calc_num_ports()` patch endpoint interpretation.
- Protocol/configuration: Palm/Visor enumeration uses vendor requests like `VISOR_GET_CONNECTION_INFORMATION`, `VISOR_REQUEST_BYTES_AVAILABLE`, `PALM_GET_EXT_CONNECTION_INFORMATION`, and `VISOR_CLOSE_NOTIFICATION`. `palm_os_3_probe()` extracts port roles and caches the reported port count in `usb_set_serial_data()`.
- Dependencies/integration: mostly generic data handling plus custom interrupt-in callback, open/close control requests, and endpoint rewrites before usb-serial port allocation finalizes.
- Risks: endpoint swapping for Treo/Kyocera and bulk-out aliasing for Clie 5 are device-specific hacks that depend on subtle hardware behavior. Some devices lie about their port layout; `visor_open()` explicitly errors if a requested higher-numbered port lacks `read_urb`.
- Study notes: this file is a good example of subdrivers mutating endpoint assignments before the core allocates ports.
