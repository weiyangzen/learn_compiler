# Research: sources/bpf-next/tools/testing/selftests/net/gre_ipv6_lladdr.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/gre_ipv6_lladdr.sh`
Purpose: Tests how GRE-family devices generate IPv6 link-local addresses and multicast routes under different `addr_gen_mode` settings.

Important symbols/configuration: `setup_basenet` seeds loopback IPv4/IPv6 underlay addresses in `NS0`. `test_gre_device` creates a `gre`, `gretap`, `ip6gre`, or `ip6gretap` device with specified `local`/`remote` underlay endpoints and mode `eui64`, `none`, `stable-privacy`, or `random`. It sets `net.ipv6.conf.gretest.addr_gen_mode`, optionally initializes `stable_secret`, then checks for scope-link `fe80::` address generation and presence of the `ff00::/8` local multicast route via `check_ipv6_device_config`. It also tests enabling LL generation after the device is already up.

Dependencies: `lib.sh`, `ip`, `sysctl`, `grep`, namespace helper `setup_ns`.

Integration role: Validates GRE netdevice IPv6 autoconfiguration behavior independently of data-plane traffic.

Risks: The script assumes `random` mode also marks the address with `stable-privacy` in `ip -6 addr show`, which is kernel behavior-dependent. Testing uses grep/return-code logic rather than parsing structured output.

Study notes: The important distinction is not payload transport, but how GRE device creation interacts with generic IPv6 per-device address-generation policy.
