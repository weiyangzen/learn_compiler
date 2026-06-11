# Research: sources/bpf-next/tools/testing/selftests/net/ovpn/test-chachapoly.sh

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ovpn/test-chachapoly.sh`
Purpose: thin scenario selector that switches `OVPN_ALG` to `chachapoly` before sourcing `test.sh`. Integration role is to rerun the shared full OVPN test plan against the CHACHA20-POLY1305 path instead of the default AES-GCM.
