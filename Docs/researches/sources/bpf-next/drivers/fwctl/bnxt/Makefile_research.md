# Research: sources/bpf-next/drivers/fwctl/bnxt/Makefile

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/fwctl/bnxt/Makefile`
Purpose: build file for the Broadcom BNXT fwctl backend.

Important symbols/configuration: `obj-$(CONFIG_FWCTL_BNXT) += bnxt_fwctl.o` and `bnxt_fwctl-y += main.o`.

Dependencies/integration: only built when BNXT vendor fwctl support is enabled. Produces the vendor module that imports the `FWCTL` symbol namespace.

Risks/study notes: trivial kbuild plumbing.
