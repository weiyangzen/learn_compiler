# Research: sources/bpf-next/include/net/ip_fib.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/ip_fib.h`
Core IPv4 FIB header defining route configuration (`fib_config`), nexthops (`fib_nh_common`, `fib_nh`), shared route objects (`fib_info`), lookup result structs, table objects, notifier payloads, multipath hash policy, and table/rule APIs. It depends on flows, netlink/rules/notifiers, inet DSCP/peer support, lwtunnel, and route-specific types, and it is the IPv4 analogue/common base that IPv6 reuses via `fib_nh_common`. Key risks are the amount of CONFIG-dependent behavior (`CONFIG_IP_MULTIPLE_TABLES`, multipath, classid), the distinction between tree refs/client refs, and subtle lookup paths that bypass rules when no custom rules exist; study `fib_info`/`fib_nh_common` lifetime, table lookup fast paths, and multipath hash field masks as user-visible ABI.
