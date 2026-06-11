# Research: sources/bpf-next/tools/testing/selftests/net/cmsg_so_mark.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/cmsg_so_mark.sh`
- Purpose: validates that `SO_MARK` set via setsockopt or cmsg changes routing outcome.
- Important symbols/configuration: namespace with dummy link and policy rules sending `fwmark $MARK` traffic to prohibit table 300; loop matrix over IPv4/IPv6, protocol (`u/i/r`), and override source (`-M` setsockopt, `-m` cmsg, or both).
- Dependencies/integration: depends entirely on `./cmsg_sender` returning `0` for allowed sends and `1` for rejected sends, plus `lib.sh` namespace helpers.
- Risks/study notes: the script only iterates `setsock cmsg both`, but still contains a dead `diff` branch; that suggests the matrix was simplified without cleaning all branches.
