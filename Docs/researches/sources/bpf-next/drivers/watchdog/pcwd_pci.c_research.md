# Research: sources/bpf-next/drivers/watchdog/pcwd_pci.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/pcwd_pci.c`
PCI Berkshire watchdog variant using raw I/O ports, command/response transactions (`send_command()`), reboot notifier shutdown, and optional temperature reporting. Key symbols are the card command set (`CMD_*`), status bits `WD_PCI_*`, heartbeat programming with 16-bit seconds, and `pcipcwd_get_timeleft()` reading remaining timeout from the board. Integration is an old pci_driver + miscdevice design; risks are singleton/global assumptions and weak validation of command success in some helper paths like timeout programming.
