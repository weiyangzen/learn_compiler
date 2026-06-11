# Research: sources/bpf-next/include/target/target_core_fabric.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/target/target_core_fabric.h`
- Purpose: fabric-driver contract for target-core. It describes how front-end protocols such as iSCSI integrate with configfs, sessions, command submission/completion, and ACL/TPG management.
- Important symbols/configuration: `struct target_core_fabric_ops` is the main fabric vtable. It covers identity (`fabric_alias`, `fabric_name`), configfs object factories, demo/protection policy queries, session lifecycle, queueing/completion hooks, and feature flags like `write_pending_must_be_called`, `direct_compl_supp`, and `direct_submit_supp`.
- Dependencies/integration: depends on `target_core_base.h` for all generic target objects and enums. Exported helpers handle session allocation/registration, command initialization/submission, TMR setup, ACL lookup, LUN mapping, and SG allocation.
- Integration role: fabrics register with `target_register_template()`, instantiate WWNs/TPGs/NPs/ACLs via configfs, then submit `se_cmd`s into target-core with `target_submit*()` helpers. `target_reverse_dma_direction()` is an important semantic adapter between target-core’s data-direction convention and DMA-mapping expectations.
- Risks/study notes: the vtable spans control plane and data plane, so fabric bugs can surface as configfs errors, wrong ACL exposure, or I/O corruption. The comments around `max_data_sg_nents`, direct completion, and write-pending behavior are essential because they alter core scheduling assumptions.
