## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_hw_types.h`
Purpose: hardware contract header for Marvell OcteonTX2/CN10K CPT blocks. It defines PCI IDs, register offsets, interrupt vector IDs, completion/error enums, and the exact in-memory/register bit layouts for CPT instructions, results, and key CSRs.

Important symbols/configuration: `OTX2_CPT_*`/`CN10K_CPT_*` device IDs, PF/LF/VF register offsets, `OTX2_CPT_INST_SIZE`, MSI-X vector counts, `union otx2_cpt_inst_s`, `union otx2_cpt_res_s`, and register overlay unions such as `otx2_cptx_lf_ctl`, `otx2_cptx_lf_done_wait`, `otx2_cptx_af_lf_ctrl`.

Dependencies: only `<linux/types.h>` plus kernel bit macros assumed by consumers. Most other driver files depend on these constants/unions to do MMIO and to encode/decode DMA-visible descriptors.

Integration role: this is the ABI surface between driver and hardware/firmware. PF, VF, mailbox, queue management, and request submission code all consume these layouts.

Risks: bitfields are architecture/endian sensitive; several comments describe hardware semantics not enforced by code; CN9K vs CN10K result layout differs (`s` vs `cn10k`), so callers must select the right accessor path.

Study notes: track which fields are software-polled (`compcode`, `done`), which are mailbox programmed (`grp`, `pri`, `ctx_ilen`), and which alignments matter (`res_addr`/result buffer, queue base, LMT line).

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_mbox_common.c`
Purpose: shared mailbox helpers for CPT PF/VF code. It builds mailbox requests, sends them synchronously, and translates common errors into Linux errno returns.

Important symbols/configuration: `otx2_cpt_send_mbox_msg()`, `otx2_cpt_send_ready_msg()`, AF register helpers (`otx2_cpt_add_write_af_reg`, `otx2_cpt_read_af_reg`, `otx2_cpt_write_af_reg`), resource attach/detach, MSI-X offset query, LF reset, and LMTST table setup.

Dependencies: `otx2_cpt_common.h`, `otx2_cptlf.h`, mailbox core APIs like `otx2_mbox_alloc_msg_rsp`, `otx2_mbox_msg_send`, `otx2_mbox_wait_for_rsp`, and message structs/enums from included headers.

Integration role: this is the control-plane transport used by both PF and VF logic to talk to the AF and to initialize logical functions before datapath traffic begins.

Risks: many helpers assume response-side state is updated asynchronously elsewhere (`are_lfs_attached`, `msix_offset` arrays); `otx2_cpt_send_mbox_msg()` collapses all non-timeout errors to `-EFAULT`, which loses detail; mailbox access serialization is left to callers.

Study notes: follow how `pcifunc`, `blkaddr`, and output pointers like `ret_val` are threaded through requests, then compare with mailbox response handlers in PF/VF mailbox files.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_reqmgr.h`
Purpose: request-manager data model plus inline SG/DMA preparation helpers. It defines software request structures, pending queue entries, command words, and the buffer packing routines used before handing work to hardware.

Important symbols/configuration: request limits (`OTX2_CPT_MAX_SG_*`, `OTX2_CPT_MAX_REQ_SIZE`), DMA mode flags, `struct otx2_cpt_req_info`, `struct otx2_cpt_inst_info`, SG component structs for legacy and CN10K SGv2, and the constructors `otx2_sg_info_create()` / `cn10k_sgv2_info_create()`.

Dependencies: `otx2_cpt_common.h`, DMA mapping APIs, `union otx2_cpt_res_s` from hw types, and request manager users in VF datapath code.

Integration role: this header bridges high-level crypto requests to the low-level instruction format by building gather/scatter lists, mapping DMA, and allocating the result buffer with hardware-required alignment.

Risks: inline helpers do substantial work inside headers; cleanup must match partially-mapped state precisely; SGv1 uses big-endian length/pointer fields while SGv2 writes host-endian fields; alignment math is nontrivial and easy to break.

Study notes: compare `setup_sgio_components()` vs `sgv2io_components_setup()` and the different memory layouts of `otx2_sg_info_create()` vs `cn10k_sgv2_info_create()`; those differences explain later capability-based dispatch in VF probe.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptlf.c`
Purpose: runtime management of CPT logical functions. It programs LF queue thresholds, AF-side LF attributes, interrupt handlers, IRQ affinity, and LF attach/init/shutdown sequencing.

Important symbols/configuration: done interrupt coalescing constants `CPT_TIMER_HOLD`/`CPT_COUNT_HOLD`, AF register mutators `cptlf_set_pri`, `cptlf_set_eng_grps_mask`, `cptlf_set_ctx_ilen`, interrupt handlers `cptlf_misc_intr_handler` and `cptlf_done_intr_handler`, plus exported init/register/unregister helpers.

Dependencies: `otx2_cpt_common.h`, `otx2_cptlf.h`, `rvu_reg.h`, mailbox AF-reg helpers, and MMIO helpers from common code.

Integration role: this is the LF lifecycle controller shared by PF inline use and VF crypto use. It allocates/activates queues, attaches engine groups, wires interrupts, and schedules tasklet-based completion handling through `lf->wqe`.

Risks: AF register changes are per-LF mailbox round trips, so partial init failure paths matter; misc interrupt handler only acknowledges one condition due to `else if` chain; init assumes `lmt_info.base` semantics supplied elsewhere.

Study notes: read alongside `otx2_cptlf.h` for the inline queue/MMIO helpers, then alongside `otx2_cptvf_reqmgr.c` to see how done interrupts drive pending-queue draining.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptlf.h`
Purpose: shared LF definitions and hot-path inline helpers. It contains queue sizing constants, LF/LFS state structs, hardware-ops abstraction, queue allocation, MMIO register programming, queue enable/disable logic, and instruction submission via LMTST.

Important symbols/configuration: queue sizing macros (`OTX2_CPT_INST_QLEN_*`), `struct otx2_cptlf_info`, `struct otx2_cptlfs_info`, `struct cpt_hw_ops`, `otx2_cpt_alloc_instruction_queues()`, `otx2_cptlf_do_disable_iqueue()`, `otx2_cpt_fill_inst()`, and `otx2_cpt_send_cmd()`.

Dependencies: SoC-specific asm/LMT support, mailbox/RVU headers, common CPT types, and request-manager types.

Integration role: this header is the core execution-path toolbox. PF and VF code both rely on it to allocate DMA-coherent instruction rings, program LF CSRs, and submit fully formed `CPT_INST_S` entries to hardware.

Risks: heavy inline MMIO logic makes call sites simple but hides expensive behavior; disable path polls hardware with fixed timeouts and sends LF reset messages inline; queue length macros encode a hardware erratum workaround that downstream users must preserve.

Study notes: understand the distinction between queue enqueue enable (`LF_CTL.ena`) and execution enable (`LF_INPROG.eena`), and how `cpt_hw_ops` lets CN10K-specific completion/result handling swap in without changing callers.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf.h`
Purpose: PF-side object model. It defines the PF device container, per-VF bookkeeping, FLR work items, and public PF mailbox/inline-LF helper prototypes.

Important symbols/configuration: `struct otx2_cptpf_dev`, `struct otx2_cptvf_info`, `struct cptpf_flr_work`, AF/PF and VF/PF mailbox instances, engine-group state, inline LF state for CPT0/CPT1, and devlink handle.

Dependencies: common CPT types, microcode/group manager header, and LF header.

Integration role: this is the top-level PF state carried through probe/remove, SR-IOV enable/disable, mailbox workqueues, engine-group programming, and inline-IPsec setup.

Risks: one struct owns many independently initialized subsystems; cleanup ordering is important; dual-block support (`lfs` plus `cpt1_lfs`) adds state branching throughout PF code.

Study notes: use this as the map when reading `otx2_cptpf_main.c`, `otx2_cptpf_mbox.c`, and `otx2_cptpf_ucode.c`.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_main.c`
Purpose: PF PCI driver entrypoint. It handles probe/remove, AF mailbox bring-up, SR-IOV lifecycle, VF/FLR interrupt setup, sysfs knobs, initial device capability discovery, engine-group initialization, and devlink registration.

Important symbols/configuration: driver names/PCI IDs, revision constants `CPT_UC_RID_*`, VF mailbox/FLR/ME interrupt enable-disable helpers, sysfs attrs `kvf_limits` and `sso_pf_func_ovrd`, `cptpf_device_init()`, `cptpf_sriov_enable()/disable()`, and `otx2_cptpf_probe()/remove()`.

Dependencies: firmware/sysfs core, hw-types header, common CPT helpers, devlink glue, ucode manager, CN10K LMTST support, RVU register macros.

Integration role: this is the PF control-plane root. It ensures the AF is reachable, sets up mailbox channels, initializes engine groups and inline-capable LFs, and exposes VFs plus management controls.

Risks: probe defers if AF is absent; partial SR-IOV enable must unwind mailbox, FLR workqueue, interrupts, and engine groups; `kvf_limits` sysfs directly controls VF LF allocation policy without additional synchronization here.

Study notes: follow resource ordering carefully: PCI enable -> MSIX -> AFPF mailbox -> ready handshake -> device init -> LMTST -> engine groups -> sysfs/devlink. That ordering explains later assumptions in VF/PF mailbox paths.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_mbox.c`
Purpose: PF mailbox dispatcher for both VF-originated requests and AF-originated responses/upcalls. It also owns PF-side inline IPsec LF setup triggered by mailbox commands.

Important symbols/configuration: `forward_to_af()`, VF local handlers for `GET_CAPS`, `GET_ENG_GRP_NUM`, `GET_KVF_LIMITS`, inline-IPsec configuration path (`handle_msg_rx_inline_ipsec_lf_cfg`, `rx_inline_ipsec_lf_cfg`, `send_inline_ipsec_inbound_msg`), AF response processors, and mailbox IRQ/work handlers.

Dependencies: common CPT helpers, PF state header, RVU register macros, mailbox message formats, LF helpers.

Integration role: this file is the PF’s mailbox policy layer. It decides which VF requests are answered locally, which are forwarded to AF, how AF responses are routed back to VFs, and how inline-IPsec mailbox flows create/manage PF-owned LFs.

Risks: mailbox forwarding copies opaque payloads and depends on exact size math; `rsrc_req_blkaddr` selects whether AF responses update `lfs` or `cpt1_lfs`, so concurrent operations on both blocks would be sensitive; `handle_msg_cpt_inst_lmtst()` submits a raw instruction from AF without extra validation here.

Study notes: pair this with `otx2_cpt_mbox_common.c` to see request construction vs response consumption, and with `otx2_cptpf_main.c` for where workqueues and interrupts are wired.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_ucode.c`
Purpose: PF-side engine-group and microcode manager. It loads firmware files, parses microcode type/version, reserves engines, programs UCODE_BASE, attaches/detaches/enables/disables cores, discovers engine capabilities, and supports devlink custom engine-group operations.

Important symbols/configuration: firmware load constants (`LOADFVC_*`, `CTX_FLUSH_TIMER_CNT`), firmware inventory helpers (`load_fw`, `get_ucode`, `get_ucode_type`), group lifecycle (`create_engine_group`, `delete_engine_group`, `create_engine_grps`, `delete_engine_grps`), mirroring logic, capability discovery via `LOAD_FVC`, and devlink hooks `otx2_cpt_dl_custom_egrp_create/delete`.

Dependencies: firmware API, string helpers, common CPT/PF/LF/request-manager headers, RVU register macros, DMA-coherent memory for microcode images.

Integration role: this is the PF’s main hardware provisioning layer. Everything crypto-capable depends on it to turn available AE/SE/IE cores plus firmware blobs into usable engine groups and to advertise capabilities to VFs.

Risks: many state transitions span firmware data, DMA allocations, engine bitmaps, and AF register writes; mirroring logic mutates requested engine counts in place; some flows assume only one control actor due to `eng_grps->lock`; failure cleanup is complex and critical.

Study notes: focus on three flows separately: default group creation, capability-discovery temporary groups, and devlink custom group creation. Also track CN10K-specific post-group AF_CTL/CTX_FLUSH/errata programming at the end of `otx2_cpt_create_eng_grps()`.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptpf_ucode.h`
Purpose: shared types and prototypes for microcode and engine-group management.

Important symbols/configuration: engine-group limits (`OTX2_CPT_MAX_ETYPES_PER_GRP`, `OTX2_CPT_MAX_ENGINES`, `OTX2_CPT_UCODE_SZ`), microcode type enums, firmware header structs, `struct otx2_cpt_ucode`, engine availability/reservation structs, mirroring metadata, `struct otx2_cpt_eng_grp_info`, and `struct otx2_cpt_eng_grps`.

Dependencies: PCI/types/module headers plus hardware/common CPT headers. Used primarily by PF main and PF mailbox code.

Integration role: this header defines the persistent model that `otx2_cptpf_ucode.c` manipulates and that PF code consults when answering VF queries or binding LFs to engine groups.

Risks: the `eng_ref_cnt` and per-group `bmap` arrays are core correctness structures; bugs in count/mask bookkeeping would misprogram shared hardware state across all consumers.

Study notes: map each struct field to the manager code: `avail` for free-count accounting, `engs[].bmap` for actual core assignment, `mirror` for ucode sharing, and `rid` for firmware directory/version selection.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf.h`
Purpose: VF-side top-level state and mailbox API declarations.

Important symbols/configuration: `struct otx2_cptvf_dev` with MMIO base, mailbox base, attached LFs, bounce buffer base, capability flags, and `eng_caps[]`; public mailbox handlers and request helpers; `blkaddr` storage for current CPT block.

Dependencies: mailbox header and LF header, which in turn pull in request-manager/common types.

Integration role: this is the VF counterpart to `otx2_cptpf.h`. Probe/remove, mailbox handling, LF initialization, and algorithm registration all route through this struct.

Risks: `eng_caps` is raw capability data copied from PF responses and later interpreted for behavior changes like SGv2 selection; incorrect initialization order would affect all subsequent datapath setup.

Study notes: use this as the anchor while reading `otx2_cptvf_main.c`, `otx2_cptvf_mbox.c`, `otx2_cptvf_reqmgr.c`, and `otx2_cptvf_algs.c`.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_algs.c`
Purpose: Linux crypto API frontend for the VF datapath. It implements skcipher and AEAD algorithms, key setup, request marshaling into CPT request format, fallback software paths, completion callbacks, and global algorithm registration across VF devices.

Important symbols/configuration: crypto constants for GCM/HMAC sizes, device-selection table `se_devices`, request builders (`create_ctx_hdr`, `create_aead_ctx_hdr`, `create_*_input/output_list`), fallback helpers, callbacks `otx2_cpt_skcipher_callback` / `otx2_cpt_aead_callback`, algorithm tables `otx2_cpt_skciphers[]` and `otx2_cpt_aeads[]`, and registration entrypoints `otx2_cpt_crypto_init/exit`.

Dependencies: kernel crypto APIs, scatterwalk helpers, request-manager APIs, CN10K context helpers from `cn10k_cpt.h`, and VF request submission via `otx2_cpt_do_request()`.

Integration role: this is the software-to-hardware translation layer used by kernel consumers. It turns crypto API requests into CPT DMA/SG commands and maps completions back to crypto callbacks.

Risks: many request paths depend on strict alignment and size checks; null-cipher HMAC mode uses custom output verification rules; fallback allocation and hardware-context init are per-transform and must unwind correctly; request builders directly manipulate scatterlists and temporary buffers.

Study notes: separate the code into four concerns: transform init/exit, setkey/authsize handling, request list construction, and final algorithm registration. The device-selection policy is intentionally simple: first registered device, queue chosen by CPU modulo queue count.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_algs.h`
Purpose: shared crypto datapath definitions for VF algorithms.

Important symbols/configuration: request-type enum, major opcodes, cipher/MAC/key-length enums, hardware FC context layouts (`otx2_cpt_encr_ctrl`, `otx2_cpt_fc_ctx`), per-transform contexts `otx2_cpt_enc_ctx` / `otx2_cpt_aead_ctx`, per-request context `otx2_cpt_req_ctx`, and algorithm registration prototypes.

Dependencies: crypto headers, common CPT types, and CN10K errata-context support.

Integration role: this header defines the exact software context blobs copied into CPT requests by `otx2_cptvf_algs.c`, and the per-request state preserved until completion.

Risks: bitfield layout in `union otx2_cpt_encr_ctrl` must match hardware expectations; key buffers are fixed-size and shared across modes; request context embeds fallback request structs, so reqsize calculations in init code are coupled to these definitions.

Study notes: read this before the algorithm implementation to decode how FC contexts, HMAC ipad/opad states, and offset-control words are assembled.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_main.c`
Purpose: VF PCI driver entrypoint. It initializes PF-VF mailbox transport, registers mailbox interrupts, discovers PF-advertised capabilities, sets up CN10K LMTST support, attaches/configures LFs, registers crypto algorithms, and tears everything down on remove.

Important symbols/configuration: mailbox interrupt enable/disable, `cptvf_register_interrupts()`, mailbox init/destroy, tasklet work init for LF completions, pending-queue allocation, `cptvf_lf_init()/shutdown()`, and PCI probe/remove functions.

Dependencies: common CPT helpers, VF state header, LF utilities, crypto frontend, CN10K support, RVU register macros.

Integration role: this is the VF’s bootstrap layer. It queries PF for engine-group numbers and limits, allocates LFs accordingly, then wires the crypto API frontend onto those hardware queues.

Risks: cleanup mixes mailbox, tasklets, LF hardware state, IRQ affinity, and crypto registration; `cptvf_lf_init()` depends on mailbox replies populating shared `lfs` fields before proceeding; one failed substep must unwind both hardware and software queue state.

Study notes: the high-level order is mailbox ready -> capability query -> optional SGv2 op selection -> LMTST init -> engine-group queries -> LF attach/init -> interrupt/tasklet/pending-queue setup -> crypto registration.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_mbox.c`
Purpose: VF mailbox receive/transmit path plus bounce-buffer handling. It synchronizes mailbox memory into a VF-private buffer, decodes PF responses, and exposes small helper functions to request engine-group numbers, kvf limits, and capabilities.

Important symbols/configuration: `otx2_cpt_mbox_bbuf_init()`, `otx2_cpt_sync_mbox_bbuf()`, mailbox IRQ/work handler pair, response parser `process_pfvf_mbox_mbox_msg()`, and send helpers `otx2_cptvf_send_eng_grp_num_msg()`, `otx2_cptvf_send_kvf_limits_msg()`, `otx2_cptvf_send_caps_msg()`.

Dependencies: common CPT/mailbox helpers and RVU register macros.

Integration role: this is the VF control-plane transport endpoint. `otx2_cptvf_main.c` and request/LF init code rely on the parsed mailbox side effects here to populate `vf_id`, engine-group IDs, kvf limits, MSI-X offsets, and capability arrays.

Risks: bounce-buffer mode rewires `mdev->mbase`, so mailbox code must consistently use `hwbase` when copying from hardware; response parsing silently ignores some message types and treats unsupported ones as errors only in logs.

Study notes: compare the local state updates here with the send helpers and with PF-side response generation in `otx2_cptpf_mbox.c`.

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_reqmgr.c`
Purpose: VF datapath request submission and completion draining. It allocates pending-queue entries, converts `otx2_cpt_req_info` into a hardware instruction, sends it to an LF, and later processes completion codes and invokes callbacks.

Important symbols/configuration: pending-entry timeout thresholds, queue stop/resume margins, command timeout, `process_request()`, `otx2_cpt_do_request()`, completion interpreter `cpt_process_ccode()`, completion-drain loop `process_pending_queue()`, and engine-group accessor `otx2_cpt_get_eng_grp_num()`.

Dependencies: VF state header, common CPT helpers, request-manager structs/helpers, LF ops (`send_cmd`, result decoding).

Integration role: this is the core asynchronous execution engine behind all VF crypto algorithms. `otx2_cptvf_algs.c` constructs requests; this file manages queue admission, DMA/result ownership, submission ordering, and callback completion.

Risks: correctness depends on pending queue order matching hardware queue order; `-EBUSY` is overloaded as a sender-throttling signal; timeout handling for `NOTDONE` can extend a request’s lifetime multiple times; callback execution occurs outside the spinlock but with info ownership transfer semantics that callers must respect.

Study notes: follow the lifecycle of `struct otx2_cpt_inst_info`: created by SG helpers, attached to a pending entry, filled into `CPT_INST_S`, completed by interrupt-driven `otx2_cpt_post_process()`, then freed in the algorithm callbacks.
