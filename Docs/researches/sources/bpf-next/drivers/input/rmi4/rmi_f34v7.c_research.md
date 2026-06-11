# Research: sources/bpf-next/drivers/input/rmi4/rmi_f34v7.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f34v7.c`
- Purpose: bootloader v7/v8 flashing backend for F34, including partition table reads, image container parsing, erase/program sequences, and bootloader entry.
- Important symbols: `rmi_f34v7_read_flash_status()`, `rmi_f34v7_write_command()`, `rmi_f34v7_read_partition_table()`, `rmi_f34v7_parse_partition_table()`, `rmi_f34v7_parse_image_info()`, `rmi_f34v7_do_reflash()`, `rmi_f34v7_start_reflash()`.
- Dependencies: F34 header layouts/constants, core RMI I/O, completions, jiffies timeouts, firmware blob contents.
- Integration role: implements the modern flashing path used by `rmi_f34.c` once the device reports bootloader version >= 7.
- Risks: image parsing trusts container offsets inside the firmware blob; update progress is counted in transferred blocks, not bytes, in some paths; partition/config size mismatches are guarded, but the workflow still performs destructive erase before all writes complete.
- Study notes: the flow is “parse device partitions, parse image containers, erase, write partition table/flash config, reset, write firmware, write configs/guest code”. That sequence is the core of the implementation.
