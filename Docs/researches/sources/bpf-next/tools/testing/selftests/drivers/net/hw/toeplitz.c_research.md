# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/toeplitz.c

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/toeplitz.c`
Purpose: userspace verifier for NIC Toeplitz RX hashing, optionally extending checks to RSS queue-to-CPU mapping or RPS CPU selection. Important symbols are the software `toeplitz()` implementation, `verify_rxhash()`/`verify_rss()`/`verify_rps()`, TPACKET_V3 ring setup with `TP_FT_REQ_FILL_RXHASH`, BPF socket filtering on protocol/dport, `read_rss_dev_info_ynl()` for hash key and indirection table, and command-line parsing for CPU lists/RPS maps. Dependencies are PF_PACKET fanout, libynl-generated ethtool bindings, `kselftest.h`, packet ring mmap, and optionally a sink TCP/UDP socket; integration role is the binary consumed by `toeplitz.py` for active verification against real traffic. Risks/study notes: assumes received packets carry hardware rxhash, uses fixed bounds like `RSS_MAX_CPUS`/`RPS_MAX_CPUS`, and fallback behavior for PACKET_FANOUT old/new APIs suggests portability concerns on older kernels.
