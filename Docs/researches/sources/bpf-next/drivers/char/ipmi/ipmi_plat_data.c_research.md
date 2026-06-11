# Research: sources/bpf-next/drivers/char/ipmi/ipmi_plat_data.c

Source group: `group-001085-bab8cddaa7a4`
Grouped report: `Docs/researches/groups/group-001085-bab8cddaa7a4_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_plat_data.c`
- **Purpose:** Helper that materializes an IPMI platform device plus software-node properties from `struct ipmi_plat_data`.
- **Important symbols/config:** `ipmi_platform_add()` builds `struct resource r[4]` and `struct property_entry pr[6]`, handling SI vs SSIF, register count/spacing defaults, optional IRQ, and properties like `"ipmi-type"`, `"slave-addr"`, `"addr-source"`, `"reg-shift"`, `"reg-size"`, and `"i2c-addr"`.
- **Dependencies:** Relies on platform device APIs, managed software nodes, and constants/types from `ipmi_plat_data.h` and `ipmi_si.h`.
- **Integration role:** Shared constructor used by hardcoded and hot-add paths to create discoverable devices consumed later by system-interface or SSIF drivers.
- **Risks:** Resource sizing is inferred from SI type (`BT` gets 3 registers, other valid SI types 2); a bad `type`, `regsize`, or `regspacing` silently produces malformed resources. Invalid/SSIF interfaces intentionally skip resources and depend entirely on properties.
- **Study notes:** This file is thin but central to fake/platform-backed enumeration. It is the bridge between parameter parsing and normal driver probe paths.
