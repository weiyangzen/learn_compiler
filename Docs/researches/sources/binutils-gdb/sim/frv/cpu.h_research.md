# Research: sources/binutils-gdb/sim/frv/cpu.h

Source group: `group-000611-c53eac639c8a`
Grouped report: `Docs/researches/groups/group-000611-c53eac639c8a_research.md`

## `sources/binutils-gdb/sim/frv/cpu.h`
- **Purpose:** machine-generated CGEN header for the FR-V simulator CPU family (`frvbf`). It defines the architectural state layout, register access API/macros, per-model pipeline bookkeeping, decoded-instruction argument buffers, semantic field storage, and a large set of instruction bitfield extraction macros.
- **Important symbols/configuration:**
  - `MAX_LIW_INSNS 1`, `MAX_PARALLEL_INSNS 8`: simulator execution-width assumptions; parallel issue support is modeled even though fetch width is 1.
  - `FRVBF_CPU_DATA`: core CPU state container. The `hardware` sub-struct holds PC, PSR/TBR/BPSR bits, `h_gr[64]`, `h_fr[64]`, `h_cpr[64]`, `h_spr[4096]`, and condition-code arrays.
  - Register access macros split into two styles:
    - direct storage access, e.g. `GET_H_CPR`, `SET_H_CPR`
    - handler-mediated access, e.g. `GET_H_GR`, `SET_H_GR`, `SET_H_PSR_S`, `GET_H_SPR`
  - Virtual-register macros expose packed views and composite registers: `*_DOUBLE`, `*_HI`, `*_LO`, byte lanes `FR_0..FR_3`, accumulators `ACC40S/ACC40U`, and `IACC0`.
  - Cover-function declarations (`frvbf_h_*_get/set`) provide a C-callable API matching the macro layer.
  - Model structs (`MODEL_FR550_DATA`, `MODEL_FR500_DATA`, `MODEL_FR400_DATA`, `MODEL_FR450_DATA`, etc.) track per-core scheduling/resource hazards with `prev_*` and `cur_*` fields.
  - `union sem_fields`, `struct argbuf`, and `struct scache` define decoded-instruction storage. `sem_fields` is the per-op operand/result scratch area; `argbuf` combines address, descriptor, trace/profile flags, semantic storage, and decoded fields.
  - `#if WITH_SCACHE_PBB` adds parallel basic block bookkeeping (`write`, `before`, `after`, `chain`) into `sem_fields`.
  - `EXTRACT_IFMT_*` macros are the decode layer: each pair declares locals and extracts FR-V instruction fields from the raw word using `EXTRACT_LSB0_UINT/SINT`.
- **Dependencies:** includes `cgen-engine.h` and relies on CGEN types/macros such as `SIM_CPU`, `IADDR`, `IDESC`, `SCACHE`, `CGEN_INSN_INT`, `EXTRACT_LSB0_*`, arithmetic helpers (`SLLHI`, `ORDI`, etc.), and likely `CPU(...)` / `FRV_SIM_CPU(...)` from the simulator framework. It also references external handwritten hooks like `frvbf_fetch_register`, `frvbf_store_register`, `frv_check_spr_write_access`, and `frvbf_h_*_set_handler`.
- **Integration role:** this is the central ABI-like contract between generated decode/semantics code and the FR-V simulator runtime. Other generated files can decode into `argbuf.fields`, execute via handler-backed register macros, and use the model structs to emulate scheduling/resource conflicts for specific FR-V variants.
- **Risks:**
  - Generated header: manual edits are fragile and likely overwritten by CGEN regeneration.
  - Setter macros are not uniform; some invoke handlers and side effects, others write arrays directly. Using the wrong access path can bypass privilege/access logic.
  - Some virtual-register setters clamp or splice subfields (`FR_0..FR_3`, hi/lo macros), so they are not simple aliases.
  - `SET_H_ACC40S/U` writes directly into `h_spr[...]` after `frv_check_spr_write_access`, while other SPR accesses go through handlers; this split is easy to misuse.
  - `union sem_fields` is extremely large and tightly coupled to generated semantic code; layout or naming drift would break decode/execute coupling.
  - `WITH_SCACHE_PBB` changes internal storage shape, so build configuration affects binary layout.
- **Study notes:** start with `FRVBF_CPU_DATA`, then the handler-backed register macros, then `argbuf`/`sem_fields`, and only after that inspect the `EXTRACT_IFMT_*` families. The extraction macros reveal instruction encodings and operand conventions directly, while the model structs show which FR-V subtargets care about timing/resource hazards.
