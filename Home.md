1. Can permutate a string with less than 10 characters
2. Can check if the given word is a dictionary word or not 
3. Dictionary word support is  only given for alphabets

## To get the permutation of a given word
```
curl -X POST \
  https://wordjumble.herokuapp.com/permute \
  -H 'Cache-Control: no-cache' \
  -H 'Content-Type: application/json' \
  -d '{
	"wordToPermutate":"hello"
}'
```

## To check if it is a dictionary word
```
curl -X POST \
  https://wordjumble.herokuapp.com/isDictionaryWord \
  -H 'Cache-Control: no-cache' \
  -H 'Content-Type: application/json' \
  -d '{
	"word":"hello"
}'
```

