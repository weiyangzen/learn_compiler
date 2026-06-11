# Research: sources/bpf-next/tools/testing/selftests/net/gre_gso.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/gre_gso.sh`
Purpose: GRE GSO/TSO functional test that copies a large random file over TCP through GRE tunnels and checks it works with NIC TSO both enabled and disabled.

Important symbols/configuration: `setup` creates `ns1`, a veth pair, and a 2 MiB random temp file. `get_linklocal` extracts link-local IPv6 addresses for the underlay. `gre_create_tun` picks `gre` or `ip6gre` based on whether the local address looks IPv4 or not. `gre_gst_test_checks` launches a `socat` TCP listener, copies the temp file once with `tso on` and once with `tso off`, and logs both results. `gre6_gso_test` actually exercises GRE-over-IPv6 underlay with both IPv4 and IPv6 overlay addresses on `gre1`.

Dependencies: `lib.sh`, `ip`, `socat`, `ethtool`, `dd`, and namespace helpers such as `setup_ns`.

Integration role: Simple end-to-end validation that segmentation offload interactions do not break GRE data transfer.

Risks: Variable scoping is loose; `gre_gst_test_checks` uses `port` from the caller. Busy-wait listener setup uses `ss` polling and a shell variable `i` without initialization, which is harmless but sloppy. Cleanup kills only one background `PID`.

Study notes: Despite the name `gre_gso_test`, the actual path is GRE over IPv6 transport; there is no separate IPv4-underlay case in the visible code.
