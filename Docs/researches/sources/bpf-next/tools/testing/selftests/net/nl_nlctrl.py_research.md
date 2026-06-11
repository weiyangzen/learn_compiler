# Research: sources/bpf-next/tools/testing/selftests/net/nl_nlctrl.py

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/nl_nlctrl.py`
- Purpose: tests the `nlctrl` generic netlink control family, especially family info and policy dump resolution for `netdev` and `ethtool`.
- Important symbols/configuration: `getfamily_do()` inspects op flags; `getfamily_dump()` validates family presence; `getpolicy_dump()` compares split-op policies (`netdev`) with full-op policies (`ethtool`); `getpolicy_by_op()` checks attribute-name resolution.
- Dependencies: `lib.py`, `NlctrlFamily`, plus `NetdevFamily` and `EthtoolFamily` for policy queries.
- Integration role: validates metadata/ABI discoverability used by YNL clients and tests generated policy maps rather than data-plane behavior.
- Risks/study notes: the comments note odd `ops` formatting from nlctrl; command IDs are hardcoded for some assertions, so op renumbering would break tests even if semantics stayed stable.
