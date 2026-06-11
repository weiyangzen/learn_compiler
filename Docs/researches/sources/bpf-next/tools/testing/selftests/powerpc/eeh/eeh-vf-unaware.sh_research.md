# Research: sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-vf-unaware.sh

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-vf-unaware.sh`
Purpose: exercise EEH recovery for VFs after unbinding drivers that do support recovery, to test the driver-unaware path. Important flow is VF enablement, optional driver unbind, error injection, and VF cleanup. Integration is again through `eeh-functions.sh`; risk is high because it actively unbinds drivers and depends on successful VF reprovisioning.
