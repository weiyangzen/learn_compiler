# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_boot_params.h

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_boot_params.h`
- Purpose: boot-parameter ABI definitions for firmware initialization, including PLL and clock programming layouts for 9113-style and 9116-style devices.
- Important symbols/config: `VALID_20`, `VALID_40`, `UMAC_CLK_*`, bit definitions for switch/clock configuration, packed structs `bootup_params` and `bootup_params_9116`, and the nested PLL/switch-clock structs.
- Integration role: consumed directly by `rsi_91x_mgmt.c` to populate bootup frames sent during the init FSM.
- Dependencies: Linux endian types and bit macros; no code, but layout correctness is protocol-critical.
- Risks: packed structs and mixed `__le16`/`__le32` fields must match firmware expectations exactly. Any change here is an ABI change, not a local refactor.
- Study notes: use this header when decoding the static boot parameter blobs in `rsi_91x_mgmt.c`.
