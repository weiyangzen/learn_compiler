**Chunk Research Notes**  
Source: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`  
Scope: partial header chunk; this view starts and ends mid-definition.

**Purpose**
This chunk is a pure register-field definition header for DCN 3.0.2 display hardware. It exposes `#define` pairs of `__SHIFT` and `*_MASK` constants used to pack/unpack MMIO register bitfields for several display pipeline blocks.

**Major visible blocks**
- `DWB_OGAM_RAMA_*` and `DWB_OGAM_RAMB_*`
  - Region-programming tables for two OGAM RAM banks (`RAMA`, `RAMB`), with per-channel `B/G/R` start, base, slope, end, and offset controls.
  - Region descriptors are packed two regions per register: `REGION_0_1`, `2_3`, ... `32_33`.
  - Common pattern:
    - LUT offset fields use `0x000001FFL` / `0x01FF0000L` => 9-bit offsets.
    - segment-count fields use `0x00007000L` / `0x70000000L` => 3-bit segment counts.
- `MPCC0` through `MPCC4`
  - Per-instance MPCC control blocks with repeated register layout for compositor/blender instances.
  - Important controls:
    - source selection: `TOP_SEL`, `BOT_SEL`, `OPP_ID`
    - blending/config: `MPCC_CONTROL`
    - state-machine / stereo-like controls: `MPCC_SM_CONTROL`
    - update locking: `MPCC_UPDATE_LOCK_SEL`
    - gains/background: `TOP_GAIN`, `BOT_GAIN_*`, `BG_*`
    - memory power/status: `MEM_PWR_CTRL`, `STATUS`
- `MPCC_OGAM0` through `MPCC_OGAM3`
  - Per-instance OGAM/LUT/gamut-remap programming blocks.
  - Include:
    - mode/select registers: `MPCC_OGAM_CONTROL`
    - LUT access: `LUT_INDEX`, `LUT_DATA`, `LUT_CONTROL`
    - full `RAMA` and `RAMB` region programming sets
    - gamut remap configuration: `GAMUT_REMAP_MODE`, `COEF_FORMAT`, coefficient registers `C11...C34` for A/B matrices

**Important symbols / configuration details**
- Naming convention is systematic: `BLOCK__FIELD__SHIFT` and `BLOCK__FIELD_MASK`.
- `addressBlock:` comments segment the header by hardware block and instance.
- Multi-instance replication is literal, not parameterized; instance number is encoded into the macro name.
- Some notable field widths from visible masks:
  - `MPCC_TOP_SEL`, `BOT_SEL`, `OPP_ID`: 4 bits
  - `MPCC_GLOBAL_ALPHA`: 8 bits
  - `MPCC_GLOBAL_GAIN`: 8 bits
  - `MPCC_BG_*`: 12 bits
  - OGAM LUT index: 9 bits
  - OGAM LUT data: 18 bits
  - start/base/slope fields in OGAM RAM controls: mostly 18-bit or 19-bit ranges depending on register

**Dependencies / integration role**
- No functions or types are defined here; this file depends only on the C preprocessor.
- Its practical dependency is on companion register-address headers and call sites that perform MMIO read/modify/write using these masks and shifts.
- Integration role is low-level ABI/tooling relevant: these constants define the software-visible bit layout for programming display hardware blocks.

**Risks**
- This chunk is incomplete: it begins mid-token and ends mid-macro, so any analysis must treat boundaries as partial.
- Heavy repetition across instances and banks makes wrong-instance or wrong-bank usage easy.
- Region programming is especially error-prone:
  - two regions packed per register
  - similar `RAMA`/`RAMB` and `B/G/R` variants
  - repeated `LUT_OFFSET` vs `NUM_SEGMENTS` fields
- Because this is mask/shift data, any mismatch with corresponding address definitions or silicon revision would silently program the wrong bits.
- The macros use `L`-suffixed constants; consumers need consistent integer-width handling in bit operations.

**Study notes**
- Read this file by `addressBlock` first, not linearly.
- Treat `DWB_OGAM_*`, `MPCCx_*`, and `MPCC_OGAMx_*` as three separate families.
- For debugging call sites, first identify:
  - hardware instance (`MPCC0`..`4`, `OGAM0`..`3`)
  - bank (`RAMA` vs `RAMB`)
  - channel (`B/G/R`)
  - region pair register (`N_N+1`)
- The file is almost certainly generated or machine-expanded from a register database; manual edits would be high-risk.
