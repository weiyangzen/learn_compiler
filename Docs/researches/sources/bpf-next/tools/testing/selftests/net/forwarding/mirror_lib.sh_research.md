# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_lib.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_lib.sh`
Purpose: generic mirror test helper library, providing tc mirror install/uninstall, basic IPv4/IPv6 packet generation, and directional span verification for raw and VLAN-encapsulated cases; important symbols are `mirror_install()`, `mirror_uninstall()`, `mirror_test()`, `do_test_span_dir_ips()`, and VLAN capture helpers; it depends on `lib.sh` capture/stat primitives and on globals like `h1`, `h2`, `swp1`; visible risk: `mirror_uninstall()` ignores its `from_dev` argument and always deletes from `$swp1`, which is fine for current callers but makes the API misleading.
