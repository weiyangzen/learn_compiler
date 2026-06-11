# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/vxlan_flooding_ipv6.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/vxlan_flooding_ipv6.sh`
- Purpose: Spectrum-1 IPv6 VxLAN flooding test where each flood record stores up to five remote VTEPs; verifies correct flood behavior through record deletions and single-entry removal.
- Key symbols/config: topology mirrors the Spectrum-2 version, but `num_remotes=20` and expectation arrays reflect `5` remotes per record; packet counting again uses ingress flower filters on `$rp2`.
- Dependencies / study notes / risks: sources `tc_common.sh` and `lib.sh`; unlike the Spectrum-2 variant, it does not install extra bridge/host drop filters around flooding setup. The generation-specific study point is the change from 4 to 5 remotes per record.
