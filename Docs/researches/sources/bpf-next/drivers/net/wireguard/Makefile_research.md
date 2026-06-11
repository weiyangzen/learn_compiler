# Research: sources/bpf-next/drivers/net/wireguard/Makefile

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wireguard/Makefile`
- Purpose: build definition for the WireGuard kernel module.
- Important symbols/config: `ccflags-y` injects `pr_fmt`; `CONFIG_WIREGUARD_DEBUG` adds `-DDEBUG`; `wireguard-y` lists all constituent objects, including generated netlink code.
- Dependencies: Kbuild object aggregation and the generated `generated/netlink.o`.
- Integration role: ties the module together and controls whether selftests/debug code in sources gated by `DEBUG` are compiled.
- Risks/study notes: `allowedips.c` includes a selftest source directly, so `DEBUG` materially changes object contents rather than just logging.
