# Research: sources/bpf-next/drivers/nfc/st-nci/st-nci.h

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st-nci/st-nci.h`
Purpose: Shared declarations for the ST-NCI driver family: flags, proprietary constants, secure-element state, and exported cross-file APIs.

Important symbols/configuration: flags `ST_NCI_RUNNING` and `ST_NCI_FACTORY_MODE`, proprietary gate/command IDs, `st_nci_se_info`, vendor subcommand enum, and `st_nci_info` holding `ndlc` plus SE state.

Dependencies/integration: central contract for core, SE, vendor-command, and transport files.

Risks/study notes: many cross-module interactions mutate `st_nci_info->flags` and nested timer/completion state; studying call ordering matters more than raw data structures here.
