# Research: sources/bpf-next/drivers/ufs/host/ufs-mediatek.h

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-mediatek.h`
- Purpose: MediaTek private ABI header covering vendor registers, link/controller states, feature/capability bits, MCQ metadata, and host-private structs.
- Important symbols: register block definitions (`REG_UFS_XOUFS_CTRL`, `REG_UFS_REFCLK_CTRL`, `REG_UFS_MTK_IP_VER`, MCQ register offsets), refclk protocol bits (`REFCLK_REQUEST/ACK`), state enums (`VS_LINK_*`, `VS_HCE_*`), host caps (`UFS_MTK_CAP_*`), and structs `ufs_mtk_host`, `ufs_mtk_clk`, `ufs_mtk_crypt_cfg`, `ufs_mtk_mcq_intr_info`.
- Dependencies/integration: heavily used by `ufs-mediatek.c` for feature gating and hardware interpretation; also defines supported IP-version constants that drive compatibility branches.
- Risks: version normalization is partly software policy, so wrong constants can misclassify hardware; capability bits directly change PM, MCQ, and regulator behavior.
- Study notes: this header provides the vocabulary for almost every MTK-specific branch in the implementation.
