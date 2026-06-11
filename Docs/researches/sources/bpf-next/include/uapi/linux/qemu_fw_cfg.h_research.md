# Research: sources/bpf-next/include/uapi/linux/qemu_fw_cfg.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/qemu_fw_cfg.h`
- Purpose/integration: ABI for QEMU `fw_cfg` firmware configuration interface, including selector IDs, file-directory entry layout, DMA access format, and vmcoreinfo metadata.
- Key symbols/deps: depends on `linux/types.h`; defines selector constants (`FW_CFG_*`), `struct fw_cfg_file`, DMA control bits and `struct fw_cfg_dma_access`, plus `struct fw_cfg_vmcoreinfo`.
- Risks/study notes: serialized fields use mixed endianness (`__be*` for fw_cfg transport, `__le*` for vmcoreinfo helper struct); selector namespace includes write and arch-local flag bits that must be masked properly.
