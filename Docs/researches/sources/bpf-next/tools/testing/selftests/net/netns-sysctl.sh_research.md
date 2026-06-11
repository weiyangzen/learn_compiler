# Research: sources/bpf-next/tools/testing/selftests/net/netns-sysctl.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netns-sysctl.sh`
- Purpose: checks that network buffer sysctls (`rmem_default`, `rmem_max`, `wmem_default`, `wmem_max`) are visible in a netns but read-only there.
- Important symbols/configuration: shell is `bash -e`; loop over `{r,w}mem_{default,max}`; writes host sysctl to `300000`, reads it from a child netns, and verifies `/proc/sys/net/core/$sc` is not writable inside the netns.
- Dependencies: `lib.sh`, `sysctl`, `ip netns`.
- Integration role: namespace sysctl ABI test, ensuring these core buffer knobs are inherited/readable but not namespace-writable.
- Risks/study notes: mutates init-net sysctls and does not restore them; narrow scope but strong assertion about write permissions in procfs.
