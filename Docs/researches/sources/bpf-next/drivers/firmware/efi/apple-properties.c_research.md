# Research: sources/bpf-next/drivers/firmware/efi/apple-properties.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/apple-properties.c`
- Purpose: parses Apple-specific EFI setup data containing device property blobs and attaches them as software nodes to Linux devices.
- Important symbols: `struct properties_header`, `struct dev_header`, `unmarshal_key_value_pairs()`, `unmarshal_devices()`, `map_properties()`, boot arg `dump_apple_properties`.
- Dependencies: x86 Apple platform detection (`x86_apple_machine`), `boot_params.hdr.setup_data`, EFI device-path parser (`efi_get_device_by_path()`), property API (`device_create_managed_software_node()`), UCS2-to-UTF8 conversion.
- Integration role: bridges firmware-provided Apple device properties into generic Linux property lookup paths for device drivers.
- Risks: heavily length-driven binary parsing; malformed lengths or path parsing failures are handled, but parsing uses arithmetic on firmware blobs and study should focus on bounds logic and cleanup/freeing of names and entries.
