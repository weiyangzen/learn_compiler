# Research: sources/bpf-next/arch/mips/loongson2ef/lemote-2f/ec_kb3310b.h

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/ec_kb3310b.h`
Purpose: public EC ABI for the board code. It declares exported helpers, SCI hook type `sci_handler`, port definitions, command codes, and a large register/bitfield catalog for temperature, fan, battery, lid, LEDs, USB, camera, WLAN, and SCI events. Integration role is central shared hardware contract; study note: many other board behaviors are impossible to read without this symbol map.
