# Research: sources/bpf-next/tools/testing/selftests/bpf/test_kmod.sh

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_kmod.sh`
- **Purpose:** Root-only wrapper to run `test_bpf` kernel module tests under several JIT/hardening sysctl combinations.
- **Key symbols/config:** `test_run`, `test_save`, `test_restore`; toggles `net.core.bpf_jit_enable` and `net.core.bpf_jit_harden`.
- **Dependencies/integration/risk notes:** Uses either built artifact `${OUTPUT}/lib/test_bpf.ko` or system-installed `test_bpf` via `modprobe`. It clears `dmesg` and greps for `FAIL`, so it is sensitive to kernel log permissions and module availability.
