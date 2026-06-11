# Research: sources/bpf-next/drivers/char/ipmi/ipmi_si_hardcode.c

Source group: `group-001085-bab8cddaa7a4`
Grouped report: `Docs/researches/groups/group-001085-bab8cddaa7a4_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_hardcode.c`
- **Purpose:** Parses module parameters for statically configured SI devices and turns them into platform devices.
- **Important symbols/config:** Arrays `addrs`, `ports`, `irqs`, `regspacings`, `regsizes`, `regshifts`, `slave_addrs`, plus `type` string parsing. `ipmi_hardcode_init_one()` fills `struct ipmi_plat_data` with `SI_HARDCODED`.
- **Dependencies:** Uses `module_param_*`, `match_string()`, `si_to_str[]`, and `ipmi_platform_add()`.
- **Integration role:** Runs during SI initialization to seed `"hardcode-ipmi-si"` platform devices before broader platform/PCI discovery. `ipmi_si_hardcode_match()` is later used to suppress firmware duplicates.
- **Risks:** No strong cross-array validation; each index independently pulls optional spacing/size/irq/shift/slave values. A malformed `type` string silently skips only that interface instance.
- **Study notes:** The string splitting is destructive on `si_type_str` in init memory. Hardcoded ports and MMIO addresses are each emitted separately, so one logical slot can generate two devices if both are set.
