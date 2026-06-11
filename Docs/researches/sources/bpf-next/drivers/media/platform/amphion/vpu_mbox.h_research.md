# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_mbox.h

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_mbox.h`
- Purpose: mailbox helper declarations.
- Important symbols/config: init/request/free/send APIs only.
- Dependencies/integration: included by core, command, and message code.
- Risks/study notes: intentionally thin wrapper over Linux mailbox APIs.
