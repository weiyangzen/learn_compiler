# Research: sources/bpf-next/drivers/nvme/target/configfs.c

Source group: `group-002935-cd2c4fc43036`
Grouped report: `Docs/researches/groups/group-002935-cd2c4fc43036_research.md`

## `sources/bpf-next/drivers/nvme/target/configfs.c`
- Purpose: Configfs control plane for the NVMe target. It exposes ports, subsystems, namespaces, hosts, ANA groups, referrals, passthrough settings, and TLS/auth-related attributes.
- Important symbols/configuration:
  - Top-level groups: `subsystems`, `ports`, `hosts`; root attribute `discovery_nqn`.
  - Port attributes cover discovery address fields (`adrfam`, `trtype`, `traddr`, `trsvcid`, `treq`, `tsas`) plus transport params (`inline_data_size`, `max_queue_size`, `mdts`, optional PI enable).
  - Namespace attributes include device path/UUID/NGUID, ANA group id, enable, buffered I/O, size revalidation, reservation enable, and optional P2P memory.
  - Subsystem attributes include host-access policy, version, serial/model/vendor IDs, firmware rev, controller-id range, max queue id, IEEE OUI, optional PI support.
  - Host auth attributes under `CONFIG_NVME_TARGET_AUTH`: DHCHAP key, controller key, hash, DH group.
  - Link handlers enforce relations: ports <-> subsystems, subsystems <-> allowed hosts.
- Dependencies:
  - Configfs core, target core management helpers, optional PCI P2P DMA, optional auth/TLS keyring support, ANA globals/semaphore, and transport enable/disable hooks.
- Integration role:
  - This is the primary runtime configuration surface for the target subsystem.
  - Stores long-lived policy/config state that later affects admin command results, transport enablement, auth selection, TLS allowance, namespace visibility, and ANA behavior.
  - `nvmet_init_configfs` registers the subsystem and creates default groups; release hooks free config objects after async teardown completes.
- Risks / tricky areas:
  - Many setters forbid mutation while a port/namespace is enabled; violating that sequencing returns errors and reflects real runtime coupling.
  - Global synchronization is nontrivial: `nvmet_config_sem`, per-subsystem locks, and `nvmet_ana_sem` are used for different scopes; link/unlink and enable/disable paths can affect live controllers.
  - TLS-related port settings (`tsas`, `treq`, `keyring`) have policy interlocks: enabling TCP TLS requires kernel support and a configured keyring, and `treq` semantics change under TLS.
  - Some store methods parse raw strings/hex/UUID text manually; malformed input paths are numerous and security-relevant.
- Study notes:
  - Best read as a schema of the target’s runtime object model.
  - Start with `nvmet_ports_make`, `nvmet_subsys_make`, and `nvmet_hosts_make_group` to see object construction, then inspect individual attribute handlers for constraints and side effects.
