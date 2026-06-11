# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/ccm.h

Source group: `group-002602-fbda7b1666dd`
Grouped report: `Docs/researches/groups/group-002602-fbda7b1666dd_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/ccm.h`
- Purpose: declares the CCM firmware protocol and the common control-message manager interface.
- Important symbols/config:
  - `enum nfp_ccm_type` enumerates request opcodes, including BPF map ops and BPF event delivery.
  - `NFP_CCM_ABI_VERSION` and `NFP_CCM_TYPE_REPLY_BIT` define wire framing.
  - `struct nfp_ccm_hdr` is the 4-byte common message header.
  - Inline helpers `nfp_ccm_get_type()` / `nfp_ccm_get_tag()` decode skb headers.
  - `struct nfp_ccm` contains the outstanding-tag bitmap, allocation cursors, reply queue, and wait queue.
  - Also declares mailbox-oriented CCM helpers (`nfp_ccm_mbox_*`), though their implementation is not shown here.
- Dependencies: bitmap/skbuff/waitqueue kernel APIs plus forward declarations for `nfp_app` and `nfp_net`.
- Integration role: foundational header shared by the generic CCM transport and feature-specific users like the BPF subsystem.
- Risks:
  - Tag space is `u16`; correct allocator discipline is critical because message matching is solely by tag/type.
  - Mailbox APIs are part of the public interface here but not visible in this subset, so behavior must be learned from their implementation elsewhere.
- Study notes: this file defines the minimal host/FW request-reply protocol all higher-level cmsg logic builds on.
