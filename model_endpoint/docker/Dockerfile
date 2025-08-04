FROM public.ecr.aws/lambda/python:3.10-x86_64

# Copy function code
ADD serving_api.tar.gz ${LAMBDA_TASK_ROOT}

RUN pip3 install -r requirements.txt --target ${LAMBDA_TASK_ROOT}

# Create directory inside image
RUN mkdir -p /root/.ollama/models

# Copy model files into image
COPY ollama_models /root/.ollama/models

# (Optional) Preload the model to speed up first response
RUN ollama run llama3 --prompt "Ready"


CMD [ "serving_api.lambda_handler" ]