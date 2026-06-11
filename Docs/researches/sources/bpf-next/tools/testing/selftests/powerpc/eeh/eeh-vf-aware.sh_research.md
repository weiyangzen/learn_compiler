# Research: sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-vf-aware.sh

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-vf-aware.sh`
Purpose: exercise EEH recovery on enabled SR-IOV VFs whose drivers support error recovery. It enables one VF per PF, filters via `eeh_can_recover`, injects failures with `eeh_one_dev`, and disables VFs afterward. Integration is layered fully on `eeh-functions.sh`; a visible risk is a likely logic bug at the end where it tests `$failed` even though only `tested`/`passed` are maintained.
