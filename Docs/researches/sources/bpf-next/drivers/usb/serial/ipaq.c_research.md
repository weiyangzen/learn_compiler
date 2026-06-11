# Research: sources/bpf-next/drivers/usb/serial/ipaq.c

Source group: `group-003453-49278706e13f`
Grouped report: `Docs/researches/groups/group-003453-49278706e13f_research.md`

## `sources/bpf-next/drivers/usb/serial/ipaq.c`
- Purpose: simple USB serial driver for PocketPC/iPAQ-style sync devices. It mostly performs device matching, a vendor-specific open handshake, endpoint selection, and configuration reset.
- Important symbols/configuration:
  - Huge `ipaq_id_table[]` covers many OEM-branded Windows CE/PocketPC/Smartphone devices.
  - Module params: `connect_retries` and `initial_wait`.
  - `ipaq_open()` delays, then retries vendor control request `0x22` with request type `0x21`, and finally delegates to `usb_serial_generic_open()`.
  - `ipaq_calc_num_ports()` normalizes composite interfaces to a single usable bulk in/out pair; for some devices it selects the second pair.
  - `ipaq_startup()` enforces active configuration value `1` and resets the configuration.
- Dependencies:
  - USB serial core generic open path.
  - Only standard USB control/bulk endpoint data; no private per-port/device state.
- Integration role:
  - Thin binding layer for many sync/modem-capable handhelds that expose a serial-like interface after a vendor poke.
  - Uses endpoint rewriting in `calc_num_ports()` to steer the generic serial core at the correct interface endpoints.
- Risks:
  - Very permissive device table with heuristic endpoint selection; composite devices could still be misbound if layouts differ.
  - `ipaq_startup()` rejects configurations not numbered `1`, despite the in-code FIXME noting known exceptions.
  - The control request semantics are inferred from sniffing and not documented by the device.
- Study notes:
  - Main logic is in the open/startup path; there is no custom read/write pipeline.
  - This is a good example of a “minimal shim” driver over the usb-serial core.
