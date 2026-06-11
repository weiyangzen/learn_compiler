# Research: sources/bpf-next/net/netfilter/ipset/Makefile

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/ipset/Makefile`
- Purpose: build map for the `ipset` subsystem.
- Important build structure:
  - Core module `ip_set.o` is composed from `ip_set_core.o`, `ip_set_getport.o`, and `pfxlen.o`.
  - Bitmap modules are one object each: `ip_set_bitmap_ip.o`, `ip_set_bitmap_ipmac.o`, `ip_set_bitmap_port.o`.
  - Hash modules are emitted per set flavor: `ip_set_hash_ip.o`, `ip_set_hash_ipmac.o`, `ip_set_hash_net*`, etc.
  - `ip_set_list_set.o` builds the list/set collection type.
- Dependencies/integration: confirms the subsystem’s split between a shared core plus per-type modules registered at load time.
- Risks/constraints:
  - Many set types are standalone modules; missing module autoload prevents userspace type creation even if core is loaded.
  - Shared generic headers (`ip_set_bitmap_gen.h`, `ip_set_hash_gen.h`) imply behavior reuse across many module objects.
- Study notes: pair each `obj-$(CONFIG_...)` here with `MODULE_ALIAS("ip_set_*:...")` in implementation files to understand module autoload paths.
