# Research: sources/bpf-next/include/net/bond_options.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/bond_options.h`
Purpose: option metadata and parsing/setter API for bonding configuration.

Important symbols/configuration: option/value flags (`BOND_OPTFLAG_*`, `BOND_VALFLAG_*`), option ID enum `BOND_OPT_*`, `struct bond_opt_value` for typed/raw option transport, `struct bond_option` for registry entries, and helper initializers `bond_opt_initval`, `bond_opt_initstr`, `bond_opt_initextra`, `bond_opt_slave_initval`.

Dependencies: generic kernel types/macros (`BIT`, `ULLONG_MAX`, `memset`, `memcpy`), netlink ack/attribute forward declarations, and `struct net_device` via the union member.

Integration role: likely shared by netlink/sysfs/module-param parsing paths to normalize option lookup, validation, value mapping, and invoking per-option setter callbacks on `struct bonding`.

Risks: `bond_opt_value` has dual string/value semantics plus an `extra` buffer capped at 16 bytes; callers must respect the “either string or numeric value” contract. The raw-value path (`BOND_OPTFLAG_RAWVAL`) shifts parsing responsibility into option-specific handlers, increasing surface for inconsistency.

Study notes: treat this as the schema layer for bond parameters. `unsuppmodes` and `values` are the key bridges from generic configuration text/numeric input into mode-specific validity checks.
