# Research: sources/bpf-next/tools/testing/selftests/net/psock_snd.sh

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/psock_snd.sh`
- Purpose and role: shell driver that runs `psock_snd` under `in_netns.sh` through a curated matrix of functional and boundary cases.
- Important symbols and dependencies: computed MTU/MSS constants, positive cases (`-d`, `-b`, `-q`, `-V`, `-v`, `-c`) and negative cases wrapped as `(! cmd)` for expected failure, plus GSO size boundary checks.
- Risks and study notes: this script documents intended success/failure semantics better than the C file alone. It is not exhaustive; it samples representative combinations rather than a full cross-product.
