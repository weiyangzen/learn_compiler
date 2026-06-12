# Chunk Research: chunk_5fa47b87aba7_0001

Source path: `sources/gcc/gcc/config/s390/s390-builtins.def`  
Line range: 1-2421

## Scope And Role

This chunk is the first 2421 lines of the S/390 builtin definition table. It is not a normal standalone C translation unit; it is an X-macro input repeatedly included by `s390-builtins.h`, `s390.cc`, and `s390-c.cc` under different `B_DEF`, `OB_DEF`, and `OB_DEF_VAR` macro definitions.

The visible chunk defines the operand-flag encoding, builtin facility/deprecation flags, and a large prefix of the S/390 builtin catalog. The catalog covers:

- Transactional execution and floating-point-control scalar builtins.
- z13 vector extension load, store, gather, scatter, insert, extract, splat, merge, pack, permute, select, unpack, arithmetic, logical, compare, rotate, and shift builtins.
- z14 (`B_VXE`) floating-vector variants and load/store length reverse variants.
- z17 (`B_VXE3`) 128-bit vector variants visible in average, compare, unpack, multiply, and related operations.
- Many deprecated compatibility variants marked with `B_DEP`.

The chunk ends in the middle of the `s390_vec_srl` overloaded builtin at line 2421. That overload family, its low-level `s390_vsrl` `B_DEF`, and later builtin families are outside this chunk.

## Macro APIs And Generated Declarations

The file-level APIs are the macro records consumed by includers:

- `B_DEF(NAME, PATTERN, ATTRS, BFLAGS, OPFLAGS, FNTYPE)` defines a non-overloaded builtin. In this chunk these rows produce `S390_BUILTIN_*` enum values, public `__builtin_*` declarations, builtin-to-RTL `CODE_FOR_*` mappings, builtin flags, and operand flags.
- `OB_DEF(NAME, FIRST_VAR_NAME, LAST_VAR_NAME, BFLAGS, FNTYPE)` defines an overloaded public builtin. The `FIRST_VAR_NAME` and `LAST_VAR_NAME` range must match contiguous `OB_DEF_VAR` enum order.
- `OB_DEF_VAR(NAME, PATTERN, FLAGS, OPFLAGS, FNTYPE)` defines one overload variant. Its `PATTERN` is usually a low-level `B_DEF` name; `MAX` means the overloaded builtin is expanded specially instead of mapping directly to one standard builtin.

Lines 151-279 define operand flag values:

- Unsigned immediate classes: `O_U1`, `O_U2`, `O_U3`, `O_U4`, `O_U5`, `O_U8`, `O_U12`, `O_U16`, `O_U32`.
- Special unsigned class: `O_M12`, a 4-bit mask restricted to values representable by bitmask `12`.
- Signed immediate classes: `O_S2`, `O_S3`, `O_S4`, `O_S5`, `O_S8`, `O_S12`, `O_S16`, `O_S32`.
- `O_ELEM`, an element selector normalized modulo the vector element count.
- `O_LIT`, requiring a literal fitting the target type.
- `O_SHIFT == 5`, with `O1_*` through `O4_*` packing up to four operand-flag slots into one integer.

Lines 285-304 define builtin flags:

- `B_INT`: internal-only builtin, not callable by users.
- `B_HTM`: transactional execution facility.
- `B_VX`: z13 vector extensions and `-mvx`.
- `B_VXE`: z14 vector extensions.
- `B_VXE2`: z15 vector extensions.
- `B_DEP`: deprecated builtin or overload variant.
- `B_NNPA`: NNPA facility.
- `B_VXE3` and `B_Z17`: z17-specific requirements.

`B_VXE3` and `B_Z17` are defined here without matching `#undef` lines in the visible flag cleanup block, unlike the older flags. That may be intentional because no prior definition existed historically, but it is a local maintenance asymmetry.

## Main Builtin Families In This Chunk

Scalar and HTM prefix:

- `tbeginc`, `tbegin`, `tbegin_nofloat`, retry variants, `tend`, `tabort`, `tx_nesting_depth`, `non_tx_store`, and `tx_assist` use `B_HTM`; `tbegin*` rows use `returns_twice_attr`, and `tabort` uses `noreturn_attr`.
- `s390_sfpc` and `s390_efpc` expose floating-point-control operations without facility flags.
- `s390_lcbb` is a `B_VX` load-count-to-block-boundary builtin with an unsigned 4-bit second operand.

Early vector data movement and element operations:

- `s390_vec_step` is an overloaded builtin with `MAX` as both range endpoints, so it has no ordinary variants in this table prefix and is resolved by special frontend expansion.
- Gather/scatter element families map typed 32-bit and 64-bit vector/index/pointer forms to `s390_vgef`, `s390_vgeg`, `s390_vscef`, and `s390_vsceg`, with element selectors constrained by `O4_U2` or `O4_U1`.
- `s390_vec_xl`, `s390_vec_xld2`, and `s390_vec_xlw4` describe typed vector loads with literal displacement operands and `MAX` patterns. The latter two are deprecated; float variants require `B_VXE`.
- `s390_vec_xst`, `s390_vec_xstd2`, `s390_vec_xstw4`, `s390_vec_store_len`, and `s390_vec_store_len_r` provide typed stores and length-limited stores. Several non-byte length variants are deprecated.
- `s390_vec_load_bndry` comments that the second operand is translated in `s390-c.cc` from byte counts such as 64, 128, and 256 into the hardware code.
- `s390_vec_load_len` and `s390_vec_store_len` comments note operand swapping in `s390-c.cc`.

Element construction and extraction:

- `s390_vec_splats`, immediate splat helpers, and `s390_vec_splat` map to `vec_splats*`, `vec_splat*`, and floating internal wrappers. Scalar 128-bit splats use `s390_vlrepq_emu` with `movti`.
- `s390_vec_insert`, `s390_vec_promote`, `s390_vec_extract`, and `s390_vec_insert_and_zero` cover element insert/extract/promote forms. Element operands use `O_ELEM`, and some comments state the first two operands are swapped in `s390-c.cc`.
- Boolean-vector insert variants are often marked `B_DEP`, while typed signed/unsigned variants remain primary.

Data rearrangement and packing:

- `s390_vec_mergeh`, `s390_vec_mergel`, `s390_vec_pack`, `s390_vec_packs`, `s390_vec_packs_cc`, `s390_vec_packsu`, and `s390_vec_packsu_cc` map many signed, unsigned, and boolean vector forms to vector merge/pack RTL patterns.
- `s390_vec_perm`, deprecated `s390_vec_permi`, `s390_vec_sel`, `s390_vec_extend_s64`, `s390_vec_unpackh`, and `s390_vec_unpackl` provide permutation, selection, sign/zero extension, and unpacking. Some 64-to-128 unpack forms require `B_VXE3`.
- `s390_vec_bperm_u128` is deprecated; `s390_vec_bperm` and `s390_vbperm` are `B_VXE`.

Arithmetic and logic:

- Add-with-carry families include `s390_vec_addc`, `s390_vec_adde`, `s390_vec_addec`, low-level `s390_vacc*` rows, and deprecated u128 compatibility rows.
- Logical `s390_vec_and`, `s390_vec_andc`, `s390_vec_nor`, and `s390_vec_or` enumerate many bool/signed/unsigned/floating combinations. Variants mixing bool vectors into typed vector operands are frequently deprecated; pure typed forms remain non-deprecated.
- `s390_vec_avg`, `s390_vec_mule`, `s390_vec_mulo`, `s390_vec_popcnt`, and checksum/popcount helpers expose average, multiply-even, multiply-odd, and population count patterns. Some 128-bit or 64-bit element operations require `B_VXE3`.

Comparisons and predicates:

- Low-level compare-with-condition-code builtins include `s390_vceq*`, `s390_vch*`, `s390_vchl*`, and floating compare forms. They usually take an `int *` condition-code output.
- Internal predicate helpers `vec_all_*` and `vec_any_*` are declared with `B_INT`, covering eq/ne/ge/gt/le/lt over signed, unsigned, integer, 128-bit, single-precision, and double-precision vector types.
- Public overloads `s390_vec_all_*` and `s390_vec_any_*` map many typed and bool variants to these internal helpers; deprecated rows preserve historical bool/signed/unsigned mixed signatures.

Rotate and shift prefix:

- `s390_vec_rl`, `s390_vec_rli`, and `s390_vec_rl_mask` cover vector rotate, rotate-immediate, and rotate-and-mask families.
- `s390_vec_sll`, `s390_vec_slb`, `s390_vec_sld`, `s390_vec_sldw`, `s390_vec_sral`, and `s390_vec_srab` define shift-left/logical, shift-left-by-byte, shift-left-double, shift-left-double-by-word, shift-right-arithmetic-logical, and shift-right-arithmetic-by-byte style families.
- The final visible lines start `s390_vec_srl`; only its `OB_DEF` and first `s390_vec_srl_u8q` variant are visible.

## Control Flow Through Consumers

The chunk's runtime effect is generated through macro inclusion:

1. `s390-builtins.h` includes this file to create enum values for non-overloaded builtins, overloaded builtins, and overloaded variants.
2. `s390.cc` includes it to initialize `bflags_builtin`, `opflags_builtin`, `bflags_overloaded_builtin`, `bflags_overloaded_builtin_var`, `opflags_overloaded_builtin_var`, `code_for_builtin`, and `s390_builtin_decls`.
3. `s390_init_builtins()` builds type nodes from `s390-builtin-types.def`, then turns each `B_DEF` and `OB_DEF` into an `add_builtin_function("__builtin_" #NAME, ...)` declaration. Attributes such as `returns_twice_attr` and `noreturn_attr` are local variables that exist specifically for rows in this file.
4. `s390-c.cc` includes this file to build overload range tables, overload variant type tables, and mappings from an `OB_DEF_VAR` to its target `S390_BUILTIN_*`.
5. `s390_resolve_overloaded_builtin()` selects an overload by comparing argument types against `BT_OV_*` records, applies facility/deprecation checks from `B_*`, validates or rewrites operands using `OPFLAGS`, and returns a call to either the low-level target builtin or a special expansion path for `MAX` variants.
6. Later backend expansion maps a selected non-overloaded builtin to `CODE_FOR_##PATTERN`; therefore every `B_DEF` `PATTERN` in this chunk must match an MD-generated `CODE_FOR_*` value.

Important frontend transformations referenced directly by comments in this chunk include operand swapping for `s390_vec_insert`, `s390_vec_load_len`, `s390_vec_store_len`, and `s390_vec_sel`, and boundary-code translation for `s390_vec_load_bndry`.

## State

This chunk defines no mutable variables itself, but it initializes several generated state tables through inclusion:

- Builtin facility and deprecation flags for standard builtins and overloaded builtins.
- Per-builtin operand immediate/element constraints.
- Dense enum order for `S390_BUILTIN_*`, `S390_OVERLOADED_BUILTIN_*`, and `S390_OVERLOADED_BUILTIN_VAR_*`.
- Function declarations stored in `s390_builtin_decls`.
- RTL pattern code mapping in `code_for_builtin`.
- Overload range and variant-to-target-builtin tables in `s390-c.cc`.

The ordering of `OB_DEF_VAR` records is semantic state: `OB_DEF` range endpoints assume all variants for that overload are contiguous and correctly ordered. Reordering rows without updating endpoints can silently change overload resolution ranges.

## Dependencies

Local and cross-file dependencies visible from this chunk:

- `s390-builtin-types.def` must define every `BT_FN_*` and `BT_OV_*` token referenced here, including pointer-qualified and opaque-vector variants.
- `s390-builtins.h` must be included after this file's macro definitions are safe to reinclude; this file defensively `#undef`s operand flag macros and most builtin flags before defining them.
- `s390.cc` supplies `returns_twice_attr`, `noreturn_attr`, type arrays, `add_builtin_function`, and `CODE_FOR_*` mappings.
- `s390-c.cc` supplies overload resolution, special `MAX` expansion, operand swapping, boundary operand translation, and `O_ELEM` modulo handling.
- Machine description files such as `vx-builtins.md` and related S/390 MD files must provide expanders/patterns named by the `PATTERN` column of each `B_DEF`.
- Target feature predicates such as `TARGET_VX`, `TARGET_VXE`, `TARGET_VXE2`, and `TARGET_VXE3` are required to enforce `B_VX`, `B_VXE`, `B_VXE2`, and `B_VXE3`.
- User-visible vector types, opaque bool vector types, integer widths, pointer qualifiers, and frontend C/C++ type compatibility rules must line up with the `BT_OV_*` overload signatures.

## Risks And Edge Cases

- The chunk boundary splits the `s390_vec_srl` overload family. This chunk alone is syntactically incomplete as a logical builtin family, although the physical file continues.
- Packed operand flags depend on `O_SHIFT == 5` and on all `O_*` values fitting in five bits. Adding a new operand flag above 31 would corrupt multi-operand flag decoding.
- `O_U12` is commented as "unsigned 16 bit literal" although its name and later `s390_const_operand_ok()` table treat it as 12 bits. The behavior appears correct in consumers, but the comment can mislead maintainers.
- `O_ELEM` operands are rewritten by masking with `n_elem - 1`; that assumes supported vector element counts are powers of two.
- Deprecated overload variants remain active enough to resolve and warn. Their presence can affect ambiguity decisions when new overloads are added.
- Many overload families contain both signed, unsigned, bool, and floating signatures that map to a single unsigned low-level builtin. Type table accuracy is critical because semantic distinctions are enforced mostly before expansion.
- `MAX` variants rely on special expansion code rather than `code_for_builtin`. Missing special handling would leave an overloaded builtin with no target builtin declaration.
- Feature flags are split between whole-overload flags and variant flags. A public overload can be broadly `B_VX` while a matching float or 128-bit variant additionally requires `B_VXE` or `B_VXE3`; both levels must be checked.
- `B_VXE3` and `B_Z17` are not `#undef`ed before definition in this visible chunk, unlike older `B_*` flags. Re-inclusion is probably safe if values are identical, but a stale external definition would trigger macro redefinition concerns.
- Because this is X-macro data, a typo in a name can fail in several different ways: enum mismatch, missing `CODE_FOR_*`, missing type token, wrong overload range, or a runtime frontend diagnostic change.

## Unresolved Cross-Chunk References

- `s390_vec_srl` starts at lines 2420-2421 and continues in the next chunk. Its remaining variants and `s390_vsrl` low-level `B_DEF` are not visible here.
- Builtin families after `s390_vec_srl`, including any later z15, NNPA, z17, or cleanup rows, are outside this chunk.
- The final state of `B_NNPA`, `B_VXE2`, `B_VXE3`, and `B_Z17` use cannot be fully assessed from this chunk because most later facility-specific builtins likely occur after line 2421.
- Whole-file macro hygiene, including any final `#undef` cleanup after all rows, is outside this chunk.
- Special expansion code for `MAX` overloads is referenced but not contained here; `s390_vec_step`, vector load/store `MAX` rows, load-pair rows, and similar entries require cross-checking with `s390-c.cc`.
- The exact RTL behavior of every `PATTERN` column is outside this file and must be correlated with S/390 machine description files for instruction semantics.
