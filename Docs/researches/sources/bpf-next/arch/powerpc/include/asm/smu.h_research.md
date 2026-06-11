# Research: sources/bpf-next/arch/powerpc/include/asm/smu.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/smu.h`
- Large interface/schema header for Apple SMU firmware interaction on G5-era systems.
- It defines many SMU command IDs and subcommands (partition, fan, battery, RTC/PRAM, I2C, power, ADC, switches, power events), kernel-side async command APIs (`smu_cmd`, `smu_queue_cmd`, `smu_simple_cmd`, `smu_i2c_cmd`), synchronous/polling helpers, SDB partition schemas, and userland command/reply headers.
- Dependencies include list handling, types, completion-style callbacks, platform device access, and RTC abstractions; integration spans power control, fan management, RTC, firmware partitions, kernel I2C transport, and a device-file user interface.
- Risks/study notes: much of the protocol is reverse-engineered and documented as uncertain in comments; many buffers are fixed-size and command-status semantics are nontrivial, especially the staged I2C flow and partition block transfers.
