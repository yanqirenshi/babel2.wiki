Welcome to the babel2 wiki!

## API

### general user API

| symbol                         | type | file           |
|--------------------------------|------|----------------|
| \*default-character-encoding\* | var  | encodings.lisp |
| list-character-encodings       | func | encodings.lisp |
| string-to-octets               | func | strings.lisp   |
| octets-to-string               | func | strings.lisp   |
| concatenate-strings-to-octets  | func | strings.lisp   |
| string-size-in-octets          | func | strings.lisp   |
| vector-size-in-chars           | func | strings.lisp   |

### types

| symbol                  | type     | file         |
|-------------------------|----------|--------------|
| unicode-char-code-limit | constant | strings.lisp |
| unicode-char            | type     | strings.lisp |
| unicode-string          | type     | strings.lisp |
| simple-unicode-string   | type     | strings.lisp |

### fixed sharp-backslash reader

| symbol                                  | type  | file                 |
|-----------------------------------------|-------|----------------------|
| enable-sharp-backslash-syntax           | macro | sharp-backslash.lisp |
| set-sharp-backslash-syntax-in-readtable | func  | sharp-backslash.lisp |

### external formats

| symbol                    | type   | file                 |
|---------------------------|--------|----------------------|
| \*default-eol-style\*     | var    | external-format.lisp |
| external-format           | class  | external-format.lisp |
| external-format-encoding  | reader | external-format.lisp |
| external-format-eol-style | reader | external-format.lisp |
| make-external-format      | func   | external-format.lisp |
| ensure-external-format    | func   | external-format.lisp |
| external-format-equal     | func   | external-format.lisp |

### conditions

#### Error

| symbol                          | type      | file             |
|---------------------------------|-----------|------------------|
| character-coding-error          | condition | encodings.lisp   |
| character-coding-error-encoding | reader    | encodings.lisp   |
| character-coding-error-buffer   | reader    | encodings.lisp   |
| character-coding-error-position | reader    | encodings.lisp   |

| symbol                          | type      | file             |
|---------------------------------|-----------|------------------|
| character-decoding-error        | condition | encodings.lisp   |
| character-decoding-error-octets | reader    | encodings.lisp   |
| character-encoding-error        | condition | encodings.lisp   |
| character-encoding-error-code   | reader    | encodings.lisp   |

| symbol                          | type      | file             |
|---------------------------------|-----------|------------------|
| end-of-input-in-character       | condition | encodings.lisp   |
| character-out-of-range          | condition | encodings.lisp   |
| invalid-utf8-starter-byte       | condition | enc-unicode.lisp |
| invalid-utf8-continuation-byte  | condition | enc-unicode.lisp |
| overlong-utf8-sequence          | condition | enc-unicode.lisp |

#### Retry

| symbol                          | type      | file             |
|---------------------------------|-----------|------------------|
| retry-code                      | symbol    | enc-jpn.lisp     |
