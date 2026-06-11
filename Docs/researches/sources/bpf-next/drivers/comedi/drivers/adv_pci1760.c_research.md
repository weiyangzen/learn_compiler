# Research: sources/bpf-next/drivers/comedi/drivers/adv_pci1760.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adv_pci1760.c`
- Command-protocol driver for Advantech PCI-1760 relay/isolated DI hardware. Core pieces are the outgoing/incoming mailbox register map, `pci1760_cmd()`/`pci1760_send_cmd()` timeout-retry logic, command constants for DO/PWM/counter/filter features, and PWM configuration implemented via `insn_config` rather than a streaming engine.
- Integration exposes 8 DI, 8 DO, 2 PWM channels, and a placeholder unused counter subdevice under PCI auto-attach. Risks: almost all functionality depends on mailbox command success with tight polling timeouts, reset sequences ignore command failures, and large parts of board capability exist in command constants but are not surfaced as Comedi subdevices.
