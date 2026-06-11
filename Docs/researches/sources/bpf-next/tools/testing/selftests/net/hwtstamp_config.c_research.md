# Research: sources/bpf-next/tools/testing/selftests/net/hwtstamp_config.c

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/hwtstamp_config.c`
Purpose: Small userspace utility to get or set NIC hardware timestamp configuration via `SIOCGHWTSTAMP`/`SIOCSHWTSTAMP`.

Important symbols/configuration: `lookup_value`/`lookup_name` map between case-insensitive strings and enum values. `tx_types[]` covers `OFF`, `ON`, `ONESTEP_SYNC`; `rx_filters[]` covers the common PTP-related `HWTSTAMP_FILTER_*` constants. `usage()` prints accepted names. `main()` accepts either `if_name` for get-only or `if_name tx_type rx_filter` for set, opens an `AF_INET/SOCK_DGRAM` socket, fills `struct ifreq` and `struct hwtstamp_config`, performs the ioctl, then prints resolved values or raw integers.

Dependencies: libc, Linux UAPI headers `linux/net_tstamp.h` and `linux/sockios.h`, and `kselftest.h` for `ARRAY_SIZE`.

Integration role: Utility-style selftest companion for validating timestamp configuration interfaces from userspace.

Risks: Uses `strcpy` into `ifr.ifr_name`, but guards length with `strlen(argv[1]) >= IFNAMSIZ`, so overflow is avoided. It only exposes enum names present in the compile-time headers; unknown newer kernel values print numerically.

Study notes: This is not a full automated pass/fail test; it is a manual/programmable probe for the hwtstamp ioctl ABI.
