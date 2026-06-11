# Research: sources/bpf-next/drivers/hwmon/pmbus/bel-pfe.c

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/bel-pfe.c`
Purpose: PMBus driver for Bel PFE1100/PFE3000 PSUs, with a platform-data quirk to skip PMBus status checks.

- Important symbols: `enum chips { pfe1100, pfe3000 }`; `pfe_plat_data.flags = PMBUS_SKIP_STATUS_CHECK`; `pfe_driver_info[]` describes one-page and seven-page devices; probe pre-sets `PMBUS_PAGE` to 0 for PFE3000 before probing.
- Dependencies: PMBus core, SMBus byte writes, platform data.
- Integration role: mostly declarative PMBus registration with one critical pre-probe page-reset workaround.
- Risks: global skip-status behavior hides some protocol issues; multi-page PFE3000 assumes fixed semantic meaning of pages 0/1/2/4/5/6 while leaving page 3 unused.
- Study notes: shows how PMBus platform data flags are used to paper over device protocol noncompliance.
