# Research: sources/gcc/gcc/gcc-urlifier.h

## Purpose
`gcc-urlifier.h` declares the public interfaces for GCC diagnostic URLification: factory creation of the general GCC URLifier, full URL construction, RAII override helpers, and the attribute-specific URLifier classes.

## Important APIs/data structures
- `std::unique_ptr<urlifier> make_gcc_urlifier (unsigned int lang_mask);` creates the general-purpose GCC documentation URLifier.
- `char *make_doc_url (const char *doc_url_suffix);` constructs full documentation URLs from suffixes.
- `class auto_override_urlifier` is an RAII type that temporarily replaces `global_dc`’s current URLifier.
- `class attribute_urlifier : public urlifier` declares constructors, `get_url_for_quoted_text`, and suffix lookup helpers for quoted attributes.
- `class auto_urlify_attributes` is a convenience RAII wrapper that instantiates an `attribute_urlifier` and immediately scopes it into `global_dc`.

## Control flow
- This header is primarily declarative, but the inline constructor for `auto_urlify_attributes` establishes a specific lifetime pattern: construct local object, push attribute URLifier into the global diagnostic context, and rely on member destruction order to pop it later via `auto_override_urlifier`.

## Dependencies
- Includes `pretty-print-urlifier.h` and `label-text.h`.
- Relies on `urlifier`, `size_t`, `std::unique_ptr`, and GCC diagnostic globals/types supplied by the surrounding include environment.

## Integration points
- Shared by `gcc-urlifier.cc` and `gcc-attribute-urlifier.cc`, giving both implementations a common public surface for diagnostic code.
- Used by diagnostic producers that want generic GCC links, attribute links, or temporary scoped URLifier overrides.
- Ties GCC diagnostic infrastructure to documentation URL generation without exposing the concrete `gcc_urlifier` implementation class.

## Risks
- `auto_override_urlifier` depends on correct push/pop pairing and URLifier object lifetime in callers; misuse could corrupt the global diagnostic context stack.
- As with other GCC headers, required includes for STL/core types are indirect; refactors in surrounding headers can surface compile issues here.
- `make_doc_url` returns raw `char *`, so callers need to follow GCC’s ownership conventions correctly.

## Test/build signals
- This header’s functionality is validated transitively by the selftests in `gcc-urlifier.cc` and `gcc-attribute-urlifier.cc`.
- Successful compilation of diagnostic code using the RAII wrappers is the main structural build signal.
