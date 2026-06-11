# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpmac-cmd.h

Source group: `group-002451-64da622d4a9e`
Grouped report: `Docs/researches/groups/group-002451-64da622d4a9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpmac-cmd.h`
- Purpose: wire-format definitions for DPMAC Management Complex commands and responses.
- Important symbols/configuration: version macros (`DPMAC_VER_MAJOR/MINOR`, `DPMAC_CMD_*`), command IDs (`DPMAC_CMDID_*`), bitfield helpers (`dpmac_set_field`, `dpmac_get_field`), and the packed request/response structs such as `dpmac_cmd_set_link_state` and `dpmac_rsp_get_attributes`.
- Dependencies: Linux types plus generic MC command encoding helpers/macros included indirectly by users of this header.
- Integration role: `dpmac.c` uses these layouts verbatim when marshalling control-plane requests to firmware.
- Risks/study notes: this header is ABI-sensitive by construction; even minor layout or endianness drift would break MC interoperability. The presence of both base and v2 command encodings shows that command-version selection is part of the compatibility surface.
