# Research: sources/bpf-next/tools/testing/selftests/net/srv6_end_flavors_test.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_flavors_test.sh`
- Purpose: topology-scale selftest for SRv6 End “flavors”, specifically `psp` on `End` behavior, including both flavor support probing and traffic validation.
- Important symbols/configuration: randomized namespace suffixing avoids collisions; routers get local SID table entries for plain `End` (`fcff:x::000e`) and PSP-flavored `End` (`fcff:x::0ef1`); `__setup_rt_policy()` composes inline seg6 policies from compact router descriptors like `3:noflv 4:psp 2:psp`.
- Dependencies/integration: requires `ip`, `ping`, `sysctl`, text utilities, dummy device support, and kernel/iproute2 support for `flavors psp`; uses no `lib.sh`, so it carries its own helpers and cleanup logic.
- Risks/study notes: support detection is explicit and good study material (`test_iproute2_supp_or_ksft_skip`, `test_kernel_supp_or_ksft_skip`); policy encoding and SID naming are central to understanding how PSP is exercised with `SL>1` vs `SL=1`.
