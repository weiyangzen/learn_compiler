# Research: sources/bpf-next/drivers/media/pci/saa7164/saa7164-reg.h

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-reg.h`
- Purpose: shared numeric contract for SAA7164 firmware/bus/register protocol.
- Important symbols/configuration:
  - Driver/firmware result codes like `SAA_OK`, `SAA_ERR_ALREADY_STOPPED`, `SAA_ERR_TIMEOUT`.
  - Bootloader status bits: `SAA_DEVICE_IMAGE_SEARCHING`, `..._LOADING`, `..._BOOTING`, corruption/no-image flags.
  - Download/status register offsets such as `SAA_DEVICE_VERSION`, `SAA_DOWNLOAD_FLAGS`, `SAA_SECONDSTAGEERROR_FLAGS`.
  - Descriptor subtype IDs and firmware control selectors (`GET_FW_VERSION_CONTROL`, `EXU_GPIO_CONTROL`, DMA state constants, encoder/audio control selectors).
- Dependencies:
  - Used throughout core/fw/api/bus code.
- Integration role:
  - This header is the ABI map between the Linux driver and SAA7164 firmware/hardware-visible descriptors.
- Risks:
  - Several namespaces overlap or duplicate (`SET_DEBUG_LEVEL_CONTROL` appears twice; `SAA_DOWNLOAD_FLAGS` and `SAA_DOWNLOAD_FLAG` alias).
  - Comments note error-code cleanup is unfinished.
- Study notes:
  - Use this as the index when decoding `saa7164-api.c` command payloads and the firmware download state machine.
