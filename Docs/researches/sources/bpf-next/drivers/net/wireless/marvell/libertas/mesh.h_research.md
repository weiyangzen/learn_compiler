# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/mesh.h

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/mesh.h`
- Purpose: mesh public interface for the classic driver, with real declarations under `CONFIG_LIBERTAS_MESH` and no-op stubs otherwise.
- Key symbols: `lbs_init_mesh()`, `lbs_start_mesh()`, `lbs_remove_mesh()`, `lbs_mesh_set_channel()`, `lbs_mesh_set_dev()`, `lbs_mesh_set_txpd()`, and `lbs_mesh_activated()`.
- Dependencies/integration: included by core, RX, and TX files; provides compile-time feature gating without scattering `#ifdef` logic.
- Risks/study notes: the stubbed branch changes behavior materially at build time; callers rely on these helpers being cheap and side-effect free when mesh is disabled.
