# Research: sources/bpf-next/drivers/char/ipmi/ipmi_si_hotmod.c

Source group: `group-001085-bab8cddaa7a4`
Grouped report: `Docs/researches/groups/group-001085-bab8cddaa7a4_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_hotmod.c`
- **Purpose:** Supports runtime add/remove of SI platform devices through the writable `hotmod` module parameter.
- **Important symbols/config:** Grammar is `add|remove,kcs|bt|smic,mem|i/o,<address>[,rsp=...][,rsi=...][,rsh=...][,irq=...][,ipmb=...]`, parsed by `parse_hotmod_str()`. Added devices get name `"hotmod-ipmi-si"` and `addr_source = SI_HOTMOD`.
- **Dependencies:** Uses module-param callback infrastructure, string parsing helpers, `ipmi_platform_add()`, and `ipmi_si_remove_by_data()`.
- **Integration role:** Runtime provisioning layer above the normal platform-device path. Removal only unregisters devices that both match the address/type and are platform devices named `"hotmod-ipmi-si"`.
- **Risks:** Parsing is destructive and permissive; malformed segments abort the whole write. `hotmod_nr` only increments for adds, so instance numbering is monotonic and not reused. Removal depends on address/type matching only, so ambiguous duplicates could be awkward.
- **Study notes:** The handler supports multiple operations in one write separated by `:`. Returned value is `strlen(val)` on success, matching sysfs-style “all bytes consumed”.
