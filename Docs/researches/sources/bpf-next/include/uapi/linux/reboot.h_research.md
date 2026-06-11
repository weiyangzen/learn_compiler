# Research: sources/bpf-next/include/uapi/linux/reboot.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/reboot.h`
- Purpose/integration: constants for the `reboot(2)` syscall magic values and reboot command selectors.
- Key symbols/deps: defines `LINUX_REBOOT_MAGIC1`, `MAGIC2*`, and command constants like `LINUX_REBOOT_CMD_RESTART`, `POWER_OFF`, `KEXEC`, `SW_SUSPEND`.
- Risks/study notes: pure numeric ABI; incorrect magic or command values fail the syscall, so these constants are the whole contract.
